# ai-service-advisor


AI Service Advisor — .NET + Neo4j starter project (Arbetsförmedlingen case worker demo)


## Goal
Provide an explainable eligibility service that returns benefits a person is eligible for and the reasoning chain.


## Run locally
1. `docker-compose up --build`
2. Wait for Neo4j to start and import `data/seed.cypher` (or run `cypher-shell` to run seed manually)
3. `curl http://localhost:5000/api/eligibility/person-1`


## Next steps
- Replace simple `MEETS` edges with evaluated rule engine
- Add authentication and authorization
- Integrate LLM for natural language explanations + RAG
- Add frontend for case workers (Blazor or React)
