# API de Consulta de CEP e Cálculo de Frete

API REST que consulta um CEP em um serviço externo (ViaCEP), retorna o endereço completo e calcula uma estimativa de frete com base na região do estado informado.

## O problema que o projeto resolve

Sistemas de e-commerce precisam, com frequência, transformar um CEP digitado pelo cliente em um endereço completo (rua, bairro, cidade, estado) e estimar o valor do frete antes da finalização da compra. Este projeto resolve esse fluxo de ponta a ponta: recebe um CEP, consulta uma API externa para obter o endereço, e aplica uma regra de negócio própria para retornar uma estimativa de frete baseada na região do país.

## Tecnologias utilizadas

- **Node.js** — ambiente de execução
- **Express** — framework para criação da API REST
- **ViaCEP** — API pública externa para consulta de CEP
- **Fetch API** — requisições HTTP para o serviço externo
- **Arquitetura MVC** (Model, Controller, Route)

## Arquitetura

O projeto segue o padrão **MVC**, deliberadamente diferente da arquitetura em camadas (Controller → Service → Repository) usada em outro projeto do portfólio, como forma de demonstrar domínio de mais de um padrão arquitetural:

- **Model** — concentra tanto a busca de dados externos (ViaCEP) quanto a regra de negócio (cálculo de frete) e o acesso ao banco
- **Controller** — recebe a requisição HTTP, aciona o Model e formata a resposta
- **Routes** — define os endpoints da API

```
├── models/
│   ├── enderecoModel.js      → consulta a ViaCEP e monta o endereço
│   └── freteModel.js          → calcula o frete estimado por região
├── controllers/
│   ├── enderecoController.js  → recebe a requisição de endereço e trata a resposta
│   └── freteController.js     → recebe a requisição de frete e trata a resposta
├── routes/
│   ├── enderecoRoutes.js
└── server.js
```

## Como rodar o projeto

1. Clone o repositório
   ```bash
   git clone <url-do-repositorio>
   cd <nome-da-pasta>
   ```

2. Instale as dependências
   ```bash
   npm install
   ```

3. Inicie o servidor
   ```bash
   node server.js
   ```

Não é necessário configurar variáveis de ambiente nesta versão: a consulta de CEP usa a API pública da ViaCEP (sem autenticação) e o cálculo de frete é feito com uma tabela fixa em memória.

O servidor sobe por padrão em `http://localhost:3000`.

## Funcionalidades

- Consulta de endereço completo a partir de um CEP
- Cálculo de frete estimado com base na região do estado (Norte, Nordeste, Centro-Oeste, Sudeste, Sul)
- Tratamento de erros para CEP inexistente e falha de conexão com o serviço externo
- Persistência do endereço consultado no banco de dados

## Endpoints

### `POST /api/enderecos`

Consulta um CEP e retorna o endereço com o frete estimado.

**Corpo da requisição:**
```json
{
  "cep": "01001000"
}
```

**Resposta de sucesso (200):**
```json
{
  "cep": "01001-000",
  "logradouro": "Praça da Sé",
  "bairro": "Sé",
  "localidade": "São Paulo",
  "uf": "SP",
  "frete": 30
}
```

**Respostas de erro:**
- `400` — CEP não informado no corpo da requisição
- `404` — CEP não encontrado na base da ViaCEP
- `500` — falha ao se comunicar com o serviço externo


## Decisões técnicas

- **Frete por região, não por distância real**: o cálculo de frete é uma consulta a uma tabela fixa de valores por estado, agrupados por região geográfica — não envolve cálculo de distância real (o que exigiria uma segunda API de geolocalização). Essa é uma simplificação deliberada, comum em sistemas reais de pequeno/médio porte.
- **MVC puro**: optado propositalmente sem uma camada de Service separada, mantendo o projeto enxuto e focado em demonstrar a integração com API externa.
- **Tratamento de erro diferenciado**: a aplicação distingue entre "CEP não encontrado" (resposta válida da ViaCEP indicando ausência do dado) e falha de conexão com o serviço externo, retornando códigos de status HTTP diferentes para cada caso.

## Próximos passos

- Persistir os endereços consultados em um banco de dados (MySQL), vinculando-os a um usuário ou pedido
- Migrar a tabela de fretes fixa no código para uma tabela no banco de dados
- Adicionar testes automatizados (Jest/Supertest)
- Documentar a API com Swagger/OpenAPI
- Deploy em ambiente de produção (Render/Railway)