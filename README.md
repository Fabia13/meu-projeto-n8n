# 🤖 n8n Workflow: Triagem Automatizada de Demandas com IA (Gemini)

Este repositório contém o arquivo JSON de um fluxo de automação desenvolvido no **n8n**. O objetivo principal deste fluxo é receber relatos textuais de demandas via Webhook, utilizar Inteligência Artificial para estruturar e categorizar os dados e catalogar tudo automaticamente em uma planilha do Google Sheets.

---

## 🚀 Como Funciona o Fluxo

1. **Recebimento (`Webhook`):** O fluxo é iniciado por uma requisição HTTP POST no endpoint `/receber-demanda`, contendo o texto bruto da demanda.
2. **Processamento com IA (`Message a model`):** O texto é enviado ao modelo **Gemini 2.5 Flash**, que extrai as informações cruciais (resumo, prioridade, departamento, tags e tarefas) e gera um retorno formatado em JSON puro.
3. **Tratamento de Dados (`Code in JavaScript`):** Um nó de código JavaScript limpa possíveis marcações de Markdown (como \`\`\`json) geradas pela IA, valida o JSON (com um plano B baseado em Regex caso a IA falhe na estrutura) e formata listas em strings separadas por vírgula, além de carimbar a data e hora local.
4. **Armazenamento (`Append row in sheet`):** Os dados tratados são inseridos como uma nova linha em uma planilha específica do Google Sheets.

---

## 📋 Pré-requisitos e Configuração da Planilha

Para que o workflow funcione corretamente após a importação, você precisa de:

1. **Credenciais no n8n:**
   * **Google Gemini (PaLM) API:** Chave de API ativa com acesso ao modelo `gemini-2.5-flash`.
   * **Google Sheets OAuth2 API:** Conexão com permissão de escrita e leitura no seu Google Drive.

2. **Estrutura da Planilha:**
   * Uma planilha no Google Sheets (`Demandas_Triagem`) contendo exatamente as seguintes colunas na primeira linha (cabeçalho da **Página 1**):
     
     | Data | Resumo | Departamento | Prioridade | Tags | Tarefas |
     | :--- | :--- | :--- | :--- | :--- | :--- |

---

## 🛠️ Como Importar para o seu n8n

1. Faça o download ou copie o conteúdo do arquivo `.json` deste repositório.
2. Abra a interface do seu **n8n**.
3. Crie um novo workflow vazio.
4. Use o atalho `Ctrl+V` (Windows/Linux) ou `Cmd+V` (Mac) para colar o fluxo diretamente na tela (ou clique nos três pontinhos `...` no canto superior direito e selecione **Import from File**).
5. Abra o nó do Gemini e o do Google Sheets para selecionar as suas credenciais ativas.
6. Altere a chave do fluxo no canto superior direito de **Inactive** para **Active**.

---

## 📬 Exemplo de Entrada (Payload)

Para testar o seu Webhook (em modo `Test URL` ou `Production URL`), envie uma requisição `POST` com o seguinte formato de corpo JSON:

```json
{
  "texto": "Preciso que a equipe de TI verifique o servidor de homologação que caiu hoje de manhã. Isso está impactando os testes pendentes e é urgente."
}
