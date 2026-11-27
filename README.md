# Leitor de placas

Aplicativo simples para celular. Você escolhe ou tira uma foto e toca em **Ler placa**. O OpenCV tenta encontrar a região da placa e o Tesseract tenta reconhecer os caracteres.

## Como abrir

Abra `index.html` em um navegador. Para usar a câmera, o navegador precisa abrir o projeto por `localhost` ou por um endereço HTTPS. Não abra `app.js` diretamente: ele é o código que a página carrega.

Na primeira vez, conecte-se à internet para carregar OpenCV e Tesseract.

## Arquivos

- `index.html`: os textos e elementos da tela.
- `styles.css`: as cores e o visual.
- `app.js`: seleção de foto, processamento com OpenCV e leitura com Tesseract.
- `descricao-projeto.pdf`: resumo do projeto para a atividade.

## Limitação

A busca da placa usa contornos simples e pode não acertar em toda foto. O OCR também pode confundir caracteres. Use uma foto próxima, frontal e bem iluminada, e confira o resultado.
