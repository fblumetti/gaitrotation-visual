<p align="center"><img src="icon-192.png" width="120" alt=""></p>

# GaitRotation Visual

App web para digitalizar manualmente os ângulos do plano transverso a partir de uma imagem ou PDF de relatório de análise de marcha (Vicon Polygon, LEME/Einstein, BTS, etc.), e gerar um relatório A4 com stick figure em vista superior e tabela das rotações.

**Single-file HTML, roda 100% no browser, sem servidor, sem upload de dados.**

## O que faz

A partir de um gráfico cinemático já gerado por um laboratório de marcha (que mostra Rotação Pélvica, Rotação do Quadril e Progressão do Pé ao longo do ciclo), você:

1. Carrega a imagem ou PDF (escolhendo a página)
2. Calibra o eixo Y de cada um dos 3 gráficos (2 toques + valores em graus)
3. Marca um ponto em cada curva (D e E) no instante de início do apoio simples
4. Gera um relatório A4 com stick figure transverso + tabela das rotações
5. Imprime ou salva como PDF direto do browser

Total: ~6 toques + ~6 valores Y por laudo. ~1 minuto por paciente após prática.

## Privacidade

Tudo roda localmente no browser. Imagens, PDFs e valores digitalizados **nunca saem do seu dispositivo**. Sem analytics, sem servidor, sem upload. PDF.js é carregado da CDN da cdnjs apenas para renderizar PDFs no cliente.

## Uso

Acesse a versão deployada (Netlify) ou abra `index.html` diretamente no Chrome / Safari / Firefox. Funciona em desktop e mobile (iOS Safari 14+ e Chrome Android testados).

Para uso recorrente no celular, abra o app no Safari/Chrome e adicione à tela inicial (Compartilhar → Adicionar à tela de início).

## Convenção de sinais

Plug-in Gait padrão: **positivo = interno**
- Pelve: rotação anterior do lado ipsilateral
- Quadril: rotação interna
- FPA (Foot Progress Angle): toe-in

O valor derivado *Pé relativo ao quadril* é calculado como `FPA − (Pelve + Quadril)`.

## Limitações

- Precisão limitada pela resolução visual do gráfico fonte (tipicamente ±2°)
- Funciona melhor com gráficos de boa qualidade (PDF nativo > screenshot > foto de tela)
- Sem persistência entre sessões — feche o browser e começa do zero
- A primeira utilização com PDF precisa de internet (~150KB do PDF.js da CDN). Depois fica em cache

## Tecnologia

HTML/CSS/JS puro, ~600 linhas num arquivo único. Sem build, sem dependências locais. PDF.js carregado lazy da cdnjs apenas se o usuário escolher um PDF.

## Contexto

Este app é a variante "visual" do projeto [GaitRotation](https://github.com/fblumetti/gaitrotation), que processa arquivos C3D diretamente (Vicon Plug-in Gait). Use esta versão quando você tem só o relatório gráfico do laudo, não o C3D bruto.

## Licença

MIT — veja [LICENSE](LICENSE).
