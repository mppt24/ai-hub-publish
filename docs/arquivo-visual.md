# Arquivo visual · ai-hub-publish

Edição pública do serviço local de chat e saúde.

**Estado:** Protótipo em avaliação.

## Infográfico do guia

[![Infográfico do guia](guia-visual.png)](guia-visual.png)

Resumo visual do âmbito do repositório e dos primeiros passos de leitura.

## Como funciona o AI Hub

```mermaid
flowchart TD
    Cliente["Cliente local"] --> Tipo{"Tipo de pedido"}
    Tipo -->|Consultar estado| API["API responde com ok"]
    Tipo -->|Enviar mensagem| Ollama["Ollama gera a resposta"]
    Ollama --> Extra{"Foi pedida resposta OpenAI?"}
    Extra -->|Não| JSON["Respostas em JSON"]
    Extra -->|Sim| OpenAI["Consulta OpenAI"]
    OpenAI --> JSON
```

O pedido de estado, em `GET /`, verifica se o Hub responde. Para conversar, o cliente envia texto para `POST /chat`. O Hub consulta sempre o Ollama primeiro e, se tiveres pedido a integração OpenAI, acrescenta uma resposta desse serviço ou a indicação de erro. Ao ativares essa opção, o Hub envia o texto do pedido ao serviço OpenAI.

**Como confirmar:** o teste local verifica a resposta `"ok": true`. Para confirmar que o modelo responde, é necessário configurar e testar o Ollama separadamente. [Guia de teste local](../README.md#testar-a-api-localmente).

## Mapa do repositório

[![Mapa de navegação com os pontos de entrada descritos a seguir.](mapa-do-repositorio.png)](mapa-do-repositorio.png)

Diagrama editorial preparado a partir dos ficheiros versionados. As ligações a seguir reproduzem o percurso em texto.

- [Serviço](../agent-hub/main.py) · Aplicação da API.
- [Contentor](../docker-compose.yml) · Configuração Docker Compose.
- [Verificação](../scripts/test_request.sh) · Teste local da resposta da API.

[Voltar ao guia](../GUIA.md) · [Apresentação do repositório](../README.md)
