# Assignment-smitha
 Part 1: Build the Ingestion API (Coding & Security)
Architecture:
┌─────────────────┐
│ Browser / API   │
└────────┬────────┘
         │ POST /api/v1/risk-score/initiate
         ▼
┌─────────────────────────┐
│ FastAPI Ingestion API   │
│                         │
│ 1. Validate JWT Scope   │
│ 2. Mask Aadhaar         │
│ 3. Save PENDING Record  │
│ 4. Publish Kafka Event  │
│ 5. Return 202 Accepted  │
└────────┬────────────────┘
         │
         ▼
┌─────────────────┐
│ Mock Database   │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Mock Kafka      │
│ Topic:          │
│ Risk_Evaluation │
│ _Requested      │
└─────────────────┘
Project Architecture:
risk-scoring-service/
│
├── app.py
├── templates/
│   └── index.html
└── requirements.txt
Requirements.txt
fastapi
uvicorn
jinja2
python-multipart
pydantic
 Part 1: Build the Ingestion API (Coding & Security)
App.py
from fastapi import FastAPI, HTTPException, Depends, Header, Request
from fastapi.responses import HTMLResponse
from fastapi.templating import Jinja2Templates
from pydantic import BaseModel, HttpUrl
from uuid import uuid4
from datetime import datetime
app = FastAPI(
    title="Risk Scoring Ingestion API",
    version="1.0"
)
templates = Jinja2Templates(directory="templates")
# --------------------------------------------------
# MOCK DATABASE
# --------------------------------------------------
DATABASE = {}
# --------------------------------------------------
# MOCK KAFKA PRODUCER
# --------------------------------------------------
class MockKafkaProducer:
    @staticmethod
    def publish(topic: str, payload: dict):
        print("\n========== KAFKA EVENT ==========")
        print("Topic :", topic)
        print("Payload :", payload)
        print("=================================\n")
kafka_producer = MockKafkaProducer()
# --------------------------------------------------
# REQUEST MODEL
# --------------------------------------------------
class RiskScoreRequest(BaseModel):
    partner_id: str
    aadhaar_number: str
    device_data: dict
    callback_url: HttpUrl
# --------------------------------------------------
# AADHAAR MASKING
# --------------------------------------------------
def mask_aadhaar(aadhaar_number: str) -> str:
    """
    123456781234 -> XXXX-XXXX-1234
    """
    aadhaar = aadhaar_number.replace("-", "").replace(" ", "")
    if len(aadhaar) != 12:
        raise ValueError("Invalid Aadhaar Number")
    return f"XXXX-XXXX-{aadhaar[-4:]}"
# --------------------------------------------------
# SECURITY MIDDLEWARE
# --------------------------------------------------
def verify_scope(authorization: str = Header(None)):
    """
    Mock Bearer token validation.
    Valid Token:
        Bearer risk-writer-token
    """
    if not authorization:
        raise HTTPException(
            status_code=401,
            detail="Authorization header missing"
        )
    if not authorization.startswith("Bearer "):
        raise HTTPException(
            status_code=401,
            detail="Invalid token type"
        )
    token = authorization.split(" ")[1]
    # Mock token scope lookup
    token_store = {
        "risk-writer-token": ["write:risk_test"],
        "read-token": ["read:risk_test"]
    }
    scopes = token_store.get(token)
    if not scopes:
        raise HTTPException(
            status_code=401,
            detail="Invalid token"
        )
    if "write:risk_test" not in scopes:
        raise HTTPException(
            status_code=403,
            detail="Missing scope write:risk_test"
        )
    return True
# --------------------------------------------------
# WEB UI
# --------------------------------------------------
@app.get("/", response_class=HTMLResponse)
async def home(request: Request):
    return templates.TemplateResponse(
        "index.html",
        {"request": request}
    )
# --------------------------------------------------
# INGESTION API
# --------------------------------------------------
@app.post("/api/v1/risk-score/initiate")
async def initiate_risk_score(
    request_data: RiskScoreRequest,
    _=Depends(verify_scope)
):
    """
    Accept risk evaluation request
    """
    transaction_id = str(uuid4())
    masked_aadhaar = mask_aadhaar(
        request_data.aadhaar_number
    )
    db_record = {
        "transaction_id": transaction_id,
        "partner_id": request_data.partner_id,
        "aadhaar_number": masked_aadhaar,
        "device_data": request_data.device_data,
        "callback_url": str(request_data.callback_url),
        "status": "PENDING",
        "created_at": datetime.utcnow().isoformat()
    }
    # Save to database
    DATABASE[transaction_id] = db_record
    # Kafka Event
    kafka_event = {
        "transaction_id": transaction_id,
        "partner_id": request_data.partner_id,
        "status": "PENDING"
    }
    kafka_producer.publish(
        topic="Risk_Evaluation_Requested",
        payload=kafka_event
    )
    return {
        "message": "Risk evaluation initiated",
        "transaction_id": transaction_id,
        "status": "PENDING"
    }, 202
Index.html
<!DOCTYPE html>
<html>
<head>
    <title>Risk Score Initiation</title>
    <style>
        body{
            font-family: Arial;
            margin:40px;
        }
        input, textarea{
            width:100%;
            padding:8px;
            margin-top:8px;
            margin-bottom:16px;
        }
        button{
            background:#0d6efd;
            color:white;
            border:none;
            padding:12px 20px;
            cursor:pointer;
        }
        #result{
            margin-top:20px;
            padding:10px;
            background:#f4f4f4;
        }
    </style>
</head>
<body>
<h2>Fraud Risk Scoring Sandbox</h2>
<label>Partner ID</label>
<input id="partner_id" value="partner_001">
<label>Aadhaar Number</label>
<input id="aadhaar" value="123456781234">
<label>Device Data (JSON)</label>
<textarea id="device_data">
{
  "ip":"192.168.1.1",
  "device":"Android"
}
</textarea>

<label>Callback URL</label>
<input id="callback_url"
value="https://client.com/webhook">
<button onclick="submitRiskRequest()">
Initiate Risk Score
</button>
<div id="result"></div>
<script>
async function submitRiskRequest(){
    let payload = {
      partner_id:
        document.getElementById('partner_id').value,
      aadhaar_number:
        document.getElementById('aadhaar').value,
      device_data:
        JSON.parse(
            document.getElementById('device_data').value
        ),
      callback_url:
        document.getElementById('callback_url').value
    };
    const response = await fetch(
      '/api/v1/risk-score/initiate',
      {
        method:'POST',
        headers:{
          'Content-Type':'application/json',
          'Authorization':
            'Bearer risk-writer-token'
        },
        body:JSON.stringify(payload)
      }
    );
    const data = await response.json();
    document.getElementById('result').innerHTML =
      '<pre>' +
      JSON.stringify(data,null,2) +
      '</pre>';
}
</script>
</body>
</html>
Example API Request
POST /api/v1/risk-score/initiate
Authorization: Bearer risk-writer-token
Content-Type: application/json
{
  "partner_id": "partner_001",
  "aadhaar_number": "123456781234",
  "device_data": {
    "ip": "192.168.1.1",
    "device": "Android"
  },
  "callback_url": "https://client.com/webhook"
}
Record Saved In Database
{
  "transaction_id": "7e8d91ef-22ab",
  "partner_id": "partner_001",
  "aadhaar_number": "XXXX-XXXX-1234",
  "device_data": {
    "ip": "192.168.1.1",
    "device": "Android"
  },
  "callback_url": "https://client.com/webhook",
  "status": "PENDING"
}
Kafka event published
{
  "transaction_id": "7e8d91ef-22ab",
  "partner_id": "partner_001",
  "status": "PENDING"
}
Expected Response
{
  "message": "Risk evaluation initiated",
  "transaction_id": "7e8d91ef-22ab",
  "status": "PENDING"
}
 Part 2: Background Worker (Coding & Concurrency)
Database schema
DATABASE = {
    "txn_123": {
        "transaction_id": "txn_123",
        "partner_id": "partner_001",
        "callback_url": "https://partner.com/webhook",
        "status": "PENDING",
        # Idempotency fields
        "processed": False,
        "callback_sent": False,
        "risk_score": None
    }
}
Kafka consumer service
import json
import random
import threading
import queue
import time
import requests
# Mock Database
DATABASE = {}
# Retry Queue
retry_queue = queue.Queue()
Callback payload
def build_callback_payload(record):
    return {
        "transaction_id": record["transaction_id"],
        "partner_id": record["partner_id"],
        "risk_score": record["risk_score"],
        "status": "COMPLETED"
    }
Idempotent database update
def mark_completed_once(transaction_id, risk_score):
    """
    Atomic-style check.
    Only first worker can mark completed.
    """
    record = DATABASE.get(transaction_id)
    if not record:
        return False
    # Already processed
    if record["processed"]:
        print(
            f"Duplicate event ignored for "
            f"{transaction_id}"
        )
        return False
    record["processed"] = True
    record["status"] = "COMPLETED"
    record["risk_score"] = risk_score
    return True
Callback sender
def send_callback(record):
    payload = build_callback_payload(record)
    response = requests.post(
        record["callback_url"],
        json=payload,
        timeout=5
    )
    if response.status_code >= 500:
        raise Exception(
            f"Partner unavailable ({response.status_code})"
        )
    return True
Retry logic
def schedule_retry(transaction_id, attempt):
    retry_job = {
        "transaction_id": transaction_id,
        "attempt": attempt
    }
    retry_queue.put(retry_job)
    print(
        f"Retry scheduled "
        f"for {transaction_id}"
    )
Retry worker
MAX_RETRIES = 5
def retry_worker():
    while True:
        job = retry_queue.get()
        transaction_id = job["transaction_id"]
        attempt = job["attempt"]
        delay = min(2 ** attempt, 60)
        time.sleep(delay)
        try:
            record = DATABASE[transaction_id]
            if record["callback_sent"]:
                continue
            send_callback(record)
            record["callback_sent"] = True
            print(
                f"Retry succeeded "
                f"for {transaction_id}"
            )
        except Exception as e:
            print(
                f"Retry failed "
                f"for {transaction_id}: {e}"
            )
            if attempt < MAX_RETRIES:
                schedule_retry(
                    transaction_id,
                    attempt + 1
                )
            else:
                print(
                    f"Dead Letter Queue => "
                    f"{transaction_id}"
                )
        finally:
            retry_queue.task_done()
Kafka event processor
def process_event(event):
    transaction_id = event["transaction_id"]
    record = DATABASE.get(transaction_id)
    if not record:
        print("Transaction not found")
        return
    #
    # IDEMPOTENCY CHECK
    #
    if record["processed"]:
        print(
            f"Duplicate Kafka Event "
            f"Ignored: {transaction_id}"
        )
        return
    risk_score = random.randint(1, 100)
    updated = mark_completed_once(
        transaction_id,
        risk_score
    )
    if not updated:
        return
    try:
        send_callback(record)
        record["callback_sent"] = True
        print(
            f"Callback sent "
            f"for {transaction_id}"
        )
    except Exception as ex:
        print(
            f"Callback failed: {ex}"
        )
        schedule_retry(
            transaction_id,
            attempt=1
        )
Kafka consumer loop
class MockKafkaConsumer:
    def poll(self):
        return {
            "transaction_id": "txn_123",
            "partner_id": "partner_001"
        }
consumer = MockKafkaConsumer()
def consumer_loop():
    while True:
        event = consumer.poll()
        if event:
            process_event(event)
Start services
if __name__ == "__main__":
    retry_thread = threading.Thread(
        target=retry_worker,
        daemon=True
    )
    retry_thread.start()
    consumer_loop()
Part 3: Secure & Optimize the Audit API (Coding)
Database schema
CREATE TABLE risk_transactions (
    transaction_id UUID PRIMARY KEY,
    partner_id VARCHAR(100) NOT NULL,
    status VARCHAR(20) NOT NULL,
    risk_score INTEGER,
    aadhaar_masked VARCHAR(20),
    callback_url VARCHAR(500),
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
Indexing strategy
-- Primary lookup
CREATE UNIQUE INDEX idx_transaction_id
ON risk_transactions(transaction_id);
-- Critical anti-IDOR index
CREATE INDEX idx_partner_transaction
ON risk_transactions(partner_id, transaction_id);
-- Status reporting
CREATE INDEX idx_partner_status
ON risk_transactions(partner_id, status);
JWT Claims example
{
  "sub": "service-client-1",
  "partner_id": "partner_001",
  "scope": "read:risk_test"
}
Authorization middleware
from fastapi import Header, HTTPException
def verify_read_scope(
    authorization: str = Header(None)
):
    """
    Mock JWT verification.
    Extract partner_id from token.
    """
    if not authorization:
        raise HTTPException(
            status_code=401,
            detail="Missing token"
        )
    token = authorization.replace(
        "Bearer ", ""
    )
    # Mock token store
    token_store = {
        "partnerA-token": {
            "partner_id": "partner_A",
            "scopes": ["read:risk_test"]
        },
        "partnerB-token": {
            "partner_id": "partner_B",
            "scopes": ["read:risk_test"]
        }
    }
    claims = token_store.get(token)
    if not claims:
        raise HTTPException(
            status_code=401,
            detail="Invalid token"
        )
    if "read:risk_test" not in claims["scopes"]:
        raise HTTPException(
            status_code=403,
            detail="Missing scope"
        )
    return claims
Fastapi Audit endpoint
from fastapi import FastAPI, Depends, HTTPException
app = FastAPI()
@app.get(
    "/api/v1/risk-score/audit/{transaction_id}"
)
async def audit_transaction(
    transaction_id: str,
    claims=Depends(verify_read_scope)
):
    partner_id = claims["partner_id"]
    #
    # SECURE QUERY
    #
    # IDOR Prevention:
    # Query is scoped by BOTH
    # partner_id and transaction_id.
    #
    sql = """
    SELECT
        transaction_id,
        status,
        risk_score,
        created_at,
        updated_at
    FROM risk_transactions
    WHERE transaction_id = :transaction_id
    AND partner_id = :partner_id
    LIMIT 1
    """
    record = db.fetch_one(
        sql,
        {
            "transaction_id": transaction_id,
            "partner_id": partner_id
        }
    )
    #
    # Do not reveal whether
    # transaction belongs to
    # another partner.
    #
    if not record:
        raise HTTPException(
            status_code=404,
            detail="Transaction not found"
        )
    return {
        "transaction_id":
            record["transaction_id"],
        "status":
            record["status"],
        "risk_score":
            record["risk_score"],
        "created_at":
            record["created_at"],
        "updated_at":
            record["updated_at"]
    }






