# Utilizacao da API (Zenvia)

### Requisicao **POST**:
[_https://hacka.us-south.cf.appdomain.cloud/api/Whatsapp/sendmessage_]

[_https://hacka.us-south.cf.appdomain.cloud/api/Whatsapp/webhookmessage_]

[_https://hacka.us-south.cf.appdomain.cloud/api/Whatsapp/webhookstatus_]

(enviar o json no body)


### **Exemplo JSONs:**

**StatusWebHook**:
    
    { 
	"id": "VALOR",
	"timestamp": "VALOR", 
  	"type": "VALOR",
  	"subscriptionId": "VALOR",
  	"channel": "VALOR",	
  	"messageId": "VALOR",
  	"contentIndex": "VALOR",
        "messageStatus":
        {
            "timestamp": "VALOR",
            "code": "VALOR",
            "description": "VALOR"
        }
    }

**MessageWebHook**:
    
    { 
	"id": "VALOR",
	"timestamp": "VALOR", 
  	"type": "VALOR",
  	"subscriptionId": "VALOR",
  	"channel": "VALOR",	
  	"direction": "VALOR",
  	"message": 
        {
            "id": "VALOR",
            "from": "VALOR",
            "to": "VALOR",
            "direction": "VALOR",
            "channel": "VALOR",
            "visitor": 
            {
                "name": "VALOR",
                "firstName": "VALOR",
                "lastName": "VALOR"
            },
            "contents":
            [{
                "type": "VALOR",
                "text": "VALOR"
            }]
        }
    }

**SendMessage**:
    
    { 
	"from": "VALOR",
	"to": "VALOR", 
  	"contents":
        [{
            "type": "VALOR",
            "text": "VALOR"
        }]  	
    }