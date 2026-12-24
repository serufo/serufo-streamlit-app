# 🎈 Recursos do Streamlit

App de demonstração, em português do Brasil, que apresenta os principais recursos do
[Streamlit](https://streamlit.io) página por página. Cada exemplo funciona de verdade e
traz um botão **Ver o código** com as linhas mínimas que o produzem, para o app servir
de aula.

Todos os dados são **sintéticos**, gerados com numpy (semente fixa) dentro do próprio
app. Nada é gravado, nenhum dado real é usado e o app não depende de rede, banco de
dados, segredos nem arquivos extras.

## O que o app mostra

| Página | Conteúdo |
| --- | --- |
| Início | O que é o Streamlit, como ele roda (de cima a baixo a cada interação), o menor app possível e um índice das páginas |
| Texto e mídia | Títulos, markdown, cores e ícones, LaTeX, blocos de código, imagem e áudio gerados com numpy |
| Dados | Cartões de métricas com variação, `st.dataframe` com `column_config` (barra de progresso, reais, minigráficos), `st.data_editor` com resumo que reage à edição, `st.json` e `st.table` |
| Gráficos | Gráficos nativos (linha, barras, área, dispersão), mapa de capitais brasileiras, Plotly e Altair com os mesmos dados e quando usar cada um |
| Entradas | Todos os widgets de entrada (botões, seletores, sliders, datas, cores, pills, segmented control, feedback) e um painel com os valores escolhidos |
| Layout | Barra lateral, colunas, abas, expander, contêiner com borda, popover e `st.empty` |
| Estado e formulários | `st.session_state` com contador e callbacks, `st.form` com envio único e `st.cache_data` com o tempo medido antes e depois do cache |
| Status e feedback | Mensagens, `st.exception`, barra de progresso, spinner, `st.status`, toast, balões e neve |
| Chat | `st.chat_message` e `st.chat_input` com um assistente de regras simples (sem IA e sem rede) e os cuidados ao trocar por um modelo de linguagem |
| Mini painel de saúde | Exemplo integrado com atendimentos fictícios de uma unidade de saúde: filtros na barra lateral, métricas, gráficos Plotly, tabela e download do CSV filtrado |

## Como rodar no seu computador

1. Instale as dependências (Python 3.10 ou mais novo):

   ```
   pip install -r requirements.txt
   ```

2. Rode o app:

   ```
   streamlit run streamlit_app.py
   ```

   O navegador abre em `http://localhost:8501`.

## Como publicar

O app pode ser publicado gratuitamente no
[Streamlit Community Cloud](https://streamlit.io/cloud): basta apontar para este
repositório e para o arquivo `streamlit_app.py`.

Como tudo está em um único arquivo e usa apenas recursos disponíveis a partir do
Streamlit 1.45, o mesmo `streamlit_app.py` também roda direto no navegador com o
[stlite](https://github.com/whitphx/stlite) (Streamlit em WebAssembly), sem servidor.
