# Utilizacao da API (Cloudant CRUD)

### Requisicao **POST**: (_Create_)
[_https://hacka.us-south.cf.appdomain.cloud/api/IBM/add_**TABLE**]

### Requisicao **PUT**: (_Update_)
[_https://hacka.us-south.cf.appdomain.cloud/api/IBM/update_**TABLE**]

### Requisicao **DELETE**: (_Delete_)
[_https://hacka.us-south.cf.appdomain.cloud/api/IBM/delete_**TABLE**]

### **Tabelas:**
* _produtor_
* _beneficiador_
* _fornecedor_
* _distribuidor_

### **Exemplo JSONs:**
* **Produtor**:
    `{ 
	"_id": "",
	"_rev": "", 
  	"nome": "VALOR",
  	"contato": "VALOR",
  	"tipoproduto": "VALOR",	
  	"status": "VALOR",
  	"materiaprima": ["VALOR","VALOR","VALOR"]
    }`

**Beneficiaro**:
    `{ 
	"_id": "",
	"_rev": "", 
  	"nome": "VALOR",
  	"contato": "VALOR",
  	"tipoproduto": "VALOR",	
  	"status": "VALOR",
  	"materiaprima": ["VALOR","VALOR","VALOR"],
  	"produto": ["VALOR", "VALOR"]
    }`

**Fornecedor**:
    `{ 
	"_id": "",
	"_rev": "", 
  	"nome": "VALOR",
  	"contato": "VALOR",
  	"tipoproduto": "VALOR",	
  	"status": "VALOR",
  	"equipamentos": ["VALOR","VALOR","VALOR"],
  	"recursos": ["VALOR", "VALOR"]
    }`

**Distribuidor**:
    `{ 
	"_id": "",
	"_rev": "", 
  	"nome": "VALOR",
  	"contato": "VALOR",
  	"tipotransporte": "VALOR",	
  	"status": "VALOR",
  	"equipamentos": ["VALOR","VALOR","VALOR"],
  	"produto": ["VALOR", "VALOR"]
    }`