```fastapi
from fastapi import FastAPI, HTTPException
from kafka import KafkaProducer
import os
import json
import requests
from pydantic import BaseModel

app = FastAPI()

# Kafka configuration
bootstrap_servers_sv1 = os.environ.get('BOOTSTRAP_SERVER_NAME')
sasl_mechanism_sv1 = os.environ.get('SASL_MECH')
security_protocol_sv1 = os.environ.get('SSL_SEC')
sasl_plain_username_sv1 = os.environ.get('SASL_USERNAME')
sasl_plain_password_sv1 = os.environ.get('SASL_PASSD')

producer = KafkaProducer(
    bootstrap_servers=bootstrap_servers_sv1,
    sasl_mechanism=sasl_mechanism_sv1,
    security_protocol=security_protocol_sv1,
    sasl_plain_username=sasl_plain_username_sv1,
    sasl_plain_password=sasl_plain_password_sv1,
    value_serializer=lambda v: json.dumps(v).encode('utf-8')
)

topic_name = 'insert_to_database'

class Message(BaseModel):
    message_date: str
    message: str

@app.post("/send_message/")
async def send_message(message: Message):
    try:
        formatted_output = json.dumps(message.dict(), ensure_ascii=False, indent=4)
        producer.send(topic_name, value=formatted_output)
        producer.flush()
        return {"status": "success", "message": "Message sent to Kafka"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/send_data_to_fastapi/")
async def send_data_to_fastapi(url: str):
    response = requests.get(url)
    if response.status_code == 200:
        return {"status": "success", "message": "Request sent successfully"}
    else:
        raise HTTPException(status_code=response.status_code, detail="Failed to send data")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```