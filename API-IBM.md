# Utilizacao da API (Cloudant CRUD)

### Requisicao **POST**: (_Create_)
[_https://hacka.us-south.cf.appdomain.cloud/api/IBM/add_**TABLE**]

### Requisicao **POST**: (_Find_)
[_https://hacka.us-south.cf.appdomain.cloud/api/IBM/postfind]

(enviar o json no body)

### Requisicao **GET**: (_Find_)
[_https://hacka.us-south.cf.appdomain.cloud/api/IBM/getfind?business=NOME_TABELA&field="NOME_CAMPO"&value=VALOR_CAMPO&limit=QTD_DE_RETORNO]

### Requisicao **PUT**: (_Update_)
[_https://hacka.us-south.cf.appdomain.cloud/api/IBM/update_**TABLE**]

(enviar o json no body)

### Requisicao **DELETE**: (_Delete_)
[_https://hacka.us-south.cf.appdomain.cloud/api/IBM/delete_**TABLE**?id=VALUE&rev=VALUE]

(enviar os parametros na query: parametros => id, rev)

### **Tabelas:**
* _produtor_
* _beneficiador_
* _fornecedor_
* _distribuidor_

### **Exemplo JSONs:**

**Finds Post**:

(Enviar a query no body, deste formato)

    { 
        "business": "NOME_TABELA",
        "field": "NOME_CAMPO", 
        "value": "VALOR_CAMPO",
        "limit": "QTDE_DE_RETORNO"
    }

**Retorno do Find**:

    {"docs": [
          {
          "_id": "VALOR",
          "_rev": "VALOR",
          "nome": "VALOR",
          "contato": "VALOR",
          "tipoproduto": "VALOR",
          "materiaprima":       [
             "VALOR",
             "VALOR",
             "VALOR"
          ],
          "status": "VALOR",
          "imagem": "VALOR",
          "url": "VALOR"
       },
          {
          "_id": "VALOR",
          "_rev": "VALOR",
          "nome": "VALOR",
          "contato": "VALOR",
          "tipoproduto": "VALOR",
          "materiaprima": [VALOR],
          "status": "VALOR",
          "imagem": "VALOR",
          "url": "VALOR"
       },
          {
          "_id": "VALOR",
          "_rev": "VALOR",
          "nome": "VALOR",
          "contato": "VALOR",
          "tipoproduto": "VALOR",
          "materiaprima": [VALOR],
          "status": "VALOR",
          "imagem": "VALOR",
          "url": "VALOR"
       },
          {
          "_id": "VALOR",
          "_rev": "VALOR",
          "nome": "VALOR",
          "contato": "VALOR",
          "tipoproduto": "VALOR",
          "materiaprima": [VALOR],
          "status": "VALOR",
          "imagem": "VALOR",
          "url": "VALOR"
       },
          {
          "_id": "VALOR",
          "_rev": "VALOR",
          "nome": "VALOR",
          "contato": "VALOR",
          "tipoproduto": "VALOR",
          "materiaprima": [VALOR],
          "status": "VALOR",
          "imagem": "VALOR",
          "url": "VALOR"
       },
          {
          "_id": "VALOR",
          "_rev": "VALOR",
          "nome": "VALOR",
          "contato": "VALOR",
          "tipoproduto": "VALOR",
          "materiaprima": [VALOR],
          "status": "VALOR",
          "imagem": "VALOR",
          "url": "VALOR"
       },
          {
          "_id": "VALOR",
          "_rev": "VALOR",
          "nome": "VALOR",
          "contato": "VALOR",
          "tipoproduto": "VALOR",
          "materiaprima": [VALOR],
          "status": "VALOR",
          "imagem": "VALOR",
          "url": "VALOR"
       }
    ]}

**Produtor**:
    
    { 
	"_id": "",
	"_rev": "", 
  	"nome": "VALOR",
  	"contato": "VALOR",
  	"tipoproduto": "VALOR",	
  	"status": "VALOR",
        "imagem": "VALOR",
        "url": "VALOR",
  	"materiaprima": ["VALOR","VALOR","VALOR"]
    }

**Beneficiaro**:
    
    { 
	"_id": "",
	"_rev": "", 
  	"nome": "VALOR",
  	"contato": "VALOR",
  	"tipoproduto": "VALOR",	
  	"status": "VALOR",
        "imagem": "VALOR",
        "url": "VALOR",
  	"materiaprima": ["VALOR","VALOR","VALOR"],
  	"produto": ["VALOR", "VALOR"]
    }

**Fornecedor**:
    
    { 
	"_id": "",
	"_rev": "", 
  	"nome": "VALOR",
  	"contato": "VALOR",
  	"tipoproduto": "VALOR",	
  	"status": "VALOR",
        "imagem": "VALOR",
        "url": "VALOR",
  	"equipamentos": ["VALOR","VALOR","VALOR"],
  	"recursos": ["VALOR", "VALOR"]
    }

**Distribuidor**:
    
    { 
	"_id": "",
	"_rev": "", 
  	"nome": "VALOR",
  	"contato": "VALOR",
  	"tipotransporte": "VALOR",	
  	"status": "VALOR",
        "imagem": "VALOR",
        "url": "VALOR",
  	"equipamentos": ["VALOR","VALOR","VALOR"],
  	"produto": ["VALOR", "VALOR"]
    }