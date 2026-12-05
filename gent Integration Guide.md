# Agent Integration Guide — TechSavvy Solutions

## 1. Propósito e Método de Acesso
Este guia documenta os procedimentos essenciais para integrar o agente de atendimento ao cliente da TechSavvy Solutions às aplicações internas por meio da API do Azure AI Foundry.

* **Endpoint (Ponto de Extremidade):** É o endereço web exclusivo (URL) através do qual as aplicações externas enviam pedidos e mensagens para o agente de IA.
* **API Key (Chave de API):** É uma credencial secreta de autenticação (semelhante a uma senha) enviada no cabeçalho das requisições para garantir que apenas sistemas autorizados acessem o modelo. *(Nota de segurança: as chaves reais nunca devem ser expostas em repositórios públicos).*
* **Método escolhido e justificativa:** Vou usar o **API Endpoint** porque a TechSavvy Solutions precisa integrar o agente de atendimento diretamente nos canais e sistemas digitais já existentes da empresa.

---

## 2. Exemplo de Código de Integração (Python)

```python
import requests

url = "https://your-endpoint-url/api/query"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
data = {
    "input": "Hello, agent!"
}

response = requests.post(url, headers=headers, json=data, timeout=15)
print(response.json())

```

---

## 3. Erros Comuns e Correções

| Código / Erro | Causa Provável | Solução / Correção Recomendada |
| :--- | :--- | :--- |
| **401 Unauthorized** | API Key ausente, expirada ou colada com espaços extras. | Verificar se a API Key está correta, ativa e sem espaços adicionais no cabeçalho. |
| **400 Bad Request** | Formato JSON inválido ou falta do campo obrigatório no corpo da requisição. | Conferir o formato dos dados enviados e garantir o cabeçalho `Content-Type: application/json`. |
| **Timeout** | Instabilidade na rede ou demora na resposta do servidor. | Verificar a conexão de rede, confirmar a URL do endpoint ou tentar novamente. |

---

## 4. Diagrama de Fluxo de Dados

```text
Usuário → Aplicação → (chama endpoint com API key) → Agente de IA
← Resposta
```

**Descrição alternativa (Alt Text):** Os dados saem do usuário, passam pela aplicação (que autentica via API key), chegam ao endpoint do agente e a resposta retorna pelo mesmo caminho.
