
Where'sBAG - Full package (frontend + backend)

Instruções rápidas:

1) Entre na pasta backend:
   cd backend
   npm install
   npm start

   Isso criará o arquivo SQLite (wheresbag.db) automaticamente e iniciará o servidor na porta 3000.

2) Abra os arquivos frontend (pasta frontend) diretamente no navegador (ex: abrir frontend/index.html).
   - O frontend faz chamadas a http://localhost:3000 (API). Certifique-se de que o backend esteja rodando.
   - Crie usuários de teste com POST /signup (ferramenta como Insomnia/Postman) ou usando um script:
     curl -X POST http://localhost:3000/signup -H 'Content-Type:application/json' -d '{"nome":"Teste","email":"c@c.com","senha":"123","tipo":"funcionario"}'

3) Fluxos:
   - Funcionário: faz login como tipo "funcionario", cadastra bagagens e altera status.
   - Cliente: faz login como "cliente" e consulta usando bagTag.

Observações:
- Senhas aqui são armazenadas em texto puro apenas para demonstração. Em produção, use hashing e autenticação adequada.
- Este projeto é um MVP local para propósitos de testes e estudo.
