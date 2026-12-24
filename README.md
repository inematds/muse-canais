# muse-canais

[![muse-canais](guia/assets/banner.jpg)](https://inematds.github.io/muse-canais/guia/)

**🇧🇷 Português · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

📖 **Guia de uso (landing + passo a passo):** **https://inematds.github.io/muse-canais/guia/**

## O que é

O muse-canais olha os seus canais do YouTube e mostra quais vídeos recentes estão indo bem acima do normal de cada canal. Serve para quem publica muito e quer repetir o que funciona em vez de adivinhar. Ele lê o feed público de cada canal (os 15 vídeos mais recentes, com as visualizações), calcula quantas visualizações por hora cada vídeo ganha e compara com o vídeo típico do mesmo canal. Os que passam de 2 vezes viram "vencedores" e, se você pedir, viram 8 ideias novas de vídeo. Precisa só de Python 3; as ideias usam o Claude Code pela assinatura.

## Usar

```bash
git clone https://github.com/inematds/muse-canais ~/projetos/muse-canais
cd ~/projetos/muse-canais
python3 muse.py --atualiza-canais --dry   # descobre os canais e só mostra
python3 muse.py --ideias                  # grava relatório + 8 ideias
```

Relatório: `~/projetos/output/muse-canais/<data>/muse.md` (e `muse.json`).

| Opção | Faz |
|---|---|
| `--ideias` | 8 ideias novas a partir dos vencedores (e das pautas do radar-pautas do dia, se houver) |
| `--n 12` | quantas ideias |
| `--limiar 3` | quantas vezes acima do normal do canal para ser vencedor (padrão 2) |
| `--canais lives1,lives11` | só esses canais |
| `--atualiza-canais` | relê a lista de canais do yt-pubx (só nome e endereço) e descobre o ID público de cada um |
| `--dry` | só imprime |

**Canais:** `canais.json` (chave, nome, endereço, ID público). No INEMA ele nasce do yt-pubx; fora dele, escreva à mão:
`{"meucanal": {"nome": "Meu canal", "url": "https://www.youtube.com/@meucanal", "id": "UC…"}}` (o ID sai com `python3 -c "import muse; print(muse.resolver_id('https://www.youtube.com/@meucanal'))"`, rodado na pasta do projeto; `--atualiza-canais` só serve para quem usa o yt-pubx).

## Como a conta é feita

- **Velocidade** = visualizações ÷ horas desde a publicação. A partir da 2ª rodada, o histórico (`estado/historico.jsonl`) também guarda o ganho entre rodadas.
- **Normal do canal** = mediana da velocidade dos vídeos com mais de 6 h, com piso de 0,5 por hora (canal quase parado não infla o resultado).
- **Vencedor** = 2× o normal ou mais, entre 6 h e 30 dias de idade, com 50+ visualizações.

## Quanto custa

O guia e o kit são gratuitos, e o relatório de vencedores sai sem pagar nada. Só as ideias novas pedem uma assinatura que inclua o Claude Code: confira o preço no site oficial. O kit não usa chave paga; as ideias gastam o limite do seu plano.

- **🧠 IA:** Só com a opção --ideias: o Claude Code lê os títulos e números dos vencedores e propõe 8 vídeos novos. É um pedido por rodada, no limite do seu plano.
- **⚙️ Programa, sem IA:** O script em Python lê os canais, calcula a velocidade de cada vídeo, acha os vencedores e grava o relatório. Não gasta IA.
- **🔌 Serviço externo:** Só as páginas e o feed público do YouTube, pela internet. É grátis, sem login e sem chave.

## O que vem no kit

Este kit serve para você descobrir quais vídeos recentes dos seus canais do YouTube estão acima do normal e repetir o que funciona, em vez de adivinhar. Para isso, você recebe:

**As peças principais**

- **[Leitor de canais](muse.py)**: lê o feed público de cada canal e traz os 15 vídeos mais recentes, com título, data e visualizações.
- **[Detector de vencedores](muse.py)**: compara cada vídeo com o normal do próprio canal e mostra até 15 que passam de 2 vezes esse ritmo.
- **[Gerador de ideias](muse.py)**: pede ao Claude Code 8 ideias a partir dos vencedores, com título, gancho, motivo, formato e canal.
- **[Relatório do dia](muse.py)**: grava os vencedores, o melhor vídeo recente de cada canal e as ideias, se você pediu, num texto com data.

**O que vem junto**

- **[Lista de canais](canais.json)**: guarda nome, endereço e código público de cada canal; vem com os do INEMA, e você troca pelos seus.
- **[Instruções para a sua IA](SKILL.md)**: ensina o Claude Code a rodar o programa e mostrar vencedores e ideias para você escolher.
- **[Agendamento diário](systemd/)**: roda a análise com ideias todo dia às 8h em computador Linux; vem desligado, e você liga se quiser.

## O processo, do início ao fim

🧠 sessão com o Nei · ⚙️ script/timer · 🤖 `claude -p` (assinatura)

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Canais | `muse.py --atualiza-canais` lê nome e endereço do yt-pubx e descobre o ID público | ⚙️ |
| 2 | Leitura | feed RSS público de cada canal (15 vídeos, visualizações) | ⚙️ |
| 3 | Conta | velocidade, normal do canal, vencedores; histórico em `estado/` | ⚙️ |
| 4 | Ideias | `--ideias`: 8 vídeos novos no padrão dos vencedores (+ pautas do radar) | 🤖 |
| 5 | Escolha | o Nei escolhe quais ideias viram vídeo | 🧠 |
| 6 | Diário (opcional) | `systemd/muse-canais.timer` às 08:00 — **vem desligado** | ⚙️ |

## Limites

- O feed público só traz os 15 vídeos mais recentes de cada canal e não traz tempo assistido nem retenção.
- Visualizações do feed atrasam algumas horas em relação ao YouTube Studio.
- As ideias veem só título e números: o conteúdo de cada vídeo novo precisa de fonte própria.

Licença: MIT.
