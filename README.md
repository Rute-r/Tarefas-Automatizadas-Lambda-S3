# Executando Tarefas Automatizadas com Lambda Function e S3

**Amazon S3**

O Amazon S3 ou Simple Storage Service é o serviço da AWS usado para armazenar arquivos na nuvem - de forma segura, escalável e acessível de qualquer lugar.

Ele funciona como um pendrive gigante da internet, você pode guardar e acessar arquivos como fotos, videos, PDFs, backups, dados de aplicação, etc.

Exemplos de uso:

- Guardar imagens de um site ou app
- Fazer backup automático de dados
- Armazenar logs, relatórios ou grandes volumes de dados

→ Buckets: funcionam como uma pasta principal onde você guarda arquivos (objetos)

→nomes precisam ser únicos

→podem possuir subpastas

→cada bucket pertence a um region

→ você pode definir permissões e politicas de acesso

→ você pode controlar quem pode abrir, ver ou editar o que está dentro

**_Amazon Lambda_**

O AWS Lambda é um serviço da Amazon que permite rodar código sem precisar de servidor.

Você só escreve a função, envia para o AWS e ele cuida de todo o resto.

Ele só roda quando algo o aciona (um evento), então ele executa e depois para automaticamente.

Um exemplo: Quando um arquivo é enviado para um S3 bucket, o Lambda pode ser acionado para redimensionar uma imagem.

Você paga somente pelo tempo de execução - se o código não rodar, não paga nada

Linguagens suportadas: Python, Java, JavaScript, C#, Go, etc.

- Sem servidor pra gerenciar
- Limite de tempo max 15 por requisição
- Executa somente quando requisitado
- Escalonamento automático

**_Amazon DynamoDB_**

Amazon DynamoDB é um serviço de banco de dados NoSQL da AWS totalmente gerenciado, rápido e escalável.

Enquanto o RDS é feito para bancos relacionais, o DynamoDb é feito para bancos não relacionais, onde os dados não seguem uma estrutura fix de tabelas e colunas. Em vez disso, os dados são armazenados em tabelas com itens e tributos, de forma flexível, como se fossem documentos JSON.

### Principais vantagens:

- Performance alta e previsível, mesmo com muitos acessos.
- Escala automática, o DynamoDB ajusta a capacidade conforme o uso
- Serverless
- Alta disponibilidade e segurança.

Mais usado para jogos online, e-commerce, aplicativos móveis e sistemas de recomendação ou chat.

**_LocalStack_**

LocalStack é uma ferramenta que permite simular serviços da AWS localmente no seu computador, ou seja, você consegue desenvolver e testar aplicações que usam serviços da AWS sem precisar estar na nuvem e sem pagar nada enquanto testa.

Ele simula:

- S3
- Lambda
- API Gateway
- SQS
- DynamoDB
- entre outros…

Benefícios:

- Redução de custos: não paga por recursos durante desenvolvimento
- Agilidade: deploys e testes ficam mais rápidos
- Sem internet: funciona offline
- Facilita testes automatizados: CI/CD sem depender da AWS real
