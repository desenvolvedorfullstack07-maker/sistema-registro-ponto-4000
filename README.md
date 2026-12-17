# PontoÁgil — Registro de Ponto com Foto (até 4.000 funcionários)

Sistema de registro de ponto **entrada/saída com foto do funcionário**, feito em **HTML, CSS e JavaScript** em um único arquivo (`index.html`), pensado para uma empresa com **4.000 funcionários**.

> ⚠️ **Demonstração sem nenhum dado real.** A base de 4.000 funcionários é fictícia (nomes, cargos e departamentos gerados no navegador) e os registros ficam salvos apenas no navegador de quem abre a página (`localStorage`).

## Como usar

1. Abra o `index.html` no navegador (ou publique no GitHub Pages).
2. Digite a **matrícula** do funcionário (ex.: `100001`) e clique em **Buscar** — ou use o botão “Usar matrícula de exemplo”.
3. Confira nome, cargo, departamento, turno e a situação do dia (dentro/fora da empresa).
4. Clique em **Ligar câmera**, posicione o funcionário e **Capture a foto** (também dá para **Enviar foto** do aparelho).
5. Confirme **ENTRADA** ou **SAÍDA**. O sistema bloqueia entrada duplicada e saída sem entrada aberta.
6. Acompanhe em **Registros**, filtre por nome/matrícula, tipo e departamento, e exporte a **planilha CSV ou Excel** em Relatórios.

> 📷 A câmera do navegador só funciona em **HTTPS ou localhost** (regra dos navegadores). No GitHub Pages (HTTPS) funciona; abrindo o arquivo local, alguns navegadores também liberam. Sem câmera, o registro é salvo com as iniciais do funcionário.

## O que o sistema tem

- **Relógio ao vivo** e painel do dia: total de funcionários, presentes agora, entradas e saídas de hoje.
- **Busca por matrícula instantânea** em base de 4.000 funcionários (índice em memória, sem travar a tela).
- **Foto no ato do ponto** pela câmera (`getUserMedia`) ou upload, reduzida para 320×240 JPEG antes de salvar.
- **Validação de sequência**: não deixa registrar duas entradas seguidas nem saída sem entrada.
- **Registros com foto em miniatura**, busca, filtros por tipo/departamento e **paginação**.
- **Lista de funcionários paginada** (25 por página) com busca e situação do dia.
- **Relatório de presença por departamento** com barras de percentual.
- **Exportação para planilha CSV e Excel** respeitando os filtros, além de impressão/PDF.
- **Responsivo**: funciona em computador, tablet e celular (totem de portaria, por exemplo).
- Persistência local em `localStorage` (versão demonstrativa).

## Performance e escala para 4.000 funcionários

A interface já nasce leve para base cheia:

- **Paginação em todas as listas** — a tela renderiza 10–25 linhas por vez, nunca milhares.
- **Índice por matrícula** (`Map`) para localizar o funcionário em milissegundos.
- **Foto comprimida** (320×240, JPEG) — cada registro pesa poucos KB.
- Busca e filtros rodam sobre os dados em memória sem recarregar a página.

### Arquitetura recomendada para produção (empresa real)

Esta versão é front-end demonstrativo. Para uso real com 4.000 funcionários, o próximo passo é ligar a tela a um back-end:

| Camada | Sugestão | Por quê |
|---|---|---|
| API | Node.js / C# / Java (REST) | Regras de ponto, autenticação e auditoria no servidor |
| Banco de dados | PostgreSQL com índice em `(matricula, data_hora)` | Consulta de espelho de ponto rápida mesmo com milhões de registros |
| Fotos | Armazenamento de arquivos (S3 ou similar) + CDN | Banco guarda só o link da foto, não a imagem |
| Cache/fila | Redis + fila de relatórios | Pico de entrada (milhares de registros em minutos) sem travar; planilha mensal gerada em segundo plano |
| Identificação | Matrícula + foto, crachá/QR Code ou biometria | Evita registro por terceiros (“ponto pelo colega”) |
| Totens | Tablets na portaria em modo quiosque | Fila de registro rápida nos horários de pico |

Estimativa de volume: 4.000 funcionários × 4 registros/dia ≈ **16 mil registros/dia** (~350 mil/mês) — volume tranquilo para PostgreSQL com os índices certos e fotos fora do banco.

## Segurança, LGPD e conformidade

- Foto do funcionário é **dado pessoal** (pode ser dado biométrico, conforme o uso): exige base legal, aviso de privacidade, controle de acesso por perfil (RH/gestor), retenção definida e registro de auditoria — alinhar com a **LGPD**.
- Em produção: login com senha criptografada (hash), HTTPS em tudo, backup automático e trilha de auditoria de alterações (ponto não se apaga, se corrige com justificativa).
- O controle de jornada eletrônico no Brasil segue a **Portaria MTP nº 671/2021** (REP-C, REP-A e REP-P). Antes de usar oficialmente para folha de pagamento, valide o modelo adotado com o DP/contabilidade e, se necessário, use coletor/software homologado. Este projeto é uma **demonstração de interface e fluxo**, não um REP homologado.

## Estrutura

```
sistema-registro-ponto-4000/
├── index.html                    # sistema completo (HTML + CSS + JS)
├── README.md                     # este arquivo
└── previa-registro-ponto.png     # imagem de prévia
```

## Tecnologias

- HTML5 semântico e CSS3 (grid, responsivo, impressão)
- JavaScript puro (sem frameworks): `getUserMedia`, Canvas, `localStorage`, Blob para planilhas
- Nenhuma dependência externa — abre em qualquer navegador moderno

---

Desenvolvido por **Francis da Silva** — Full Stack & Designer · Volta Redonda/RJ
