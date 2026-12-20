# Atividades compensatórias · Fundamentos de Jornalismo

PUC-Campinas · 2026/2 · Prof. Artur Araujo

Atividades compensatórias individuais, online, para quem não fez "Os dois lados do boato" (vale 1,0) ou o Plantão dos 8 (vale 3,0).

## Como funciona

- O aluno entra com o nome completo. O servidor (Google Apps Script) reconhece qual atividade ele deve e sorteia um caso de jornal daquela atividade.
- O cronômetro (o tempo de uma aula, 90 minutos) corre no servidor a partir do clique em "Começar" e não para.
- Não há recomeço: voltar com o mesmo nome retoma o mesmo caso, com o tempo que restar.
- As respostas são salvas a cada 30 segundos; quando o tempo zera, a entrega é automática.
- Cada acesso grava horário, IP, aparelho e quantas vezes a página saiu da tela.
- Cinco questões dissertativas por caso.

## Arquivos

- `index.html`, `style.css`, `app.js`: a página.
- `config.js`: endereço do app da Web do Apps Script.
- `apps-script/Code.gs`: o servidor. O banco de casos (com o gabarito) e a lista de quem deve cada atividade ficam num arquivo privado no Drive do professor, fora deste repositório.

Autoria: Artur Vasconcellos Araujo, Jornalismo, PUC-Campinas. Lattes: http://lattes.cnpq.br/9595280289906682 · ORCID: https://orcid.org/0009-0000-2811-7380
