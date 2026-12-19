![Dragon Warrior Monsters: Tradução PT-BR · Setor 16](docs/img/capa.png)

# Dragon Warrior Monsters (PT-BR)

Tradução de **Dragon Warrior Monsters** (Game Boy Color, Enix) para o
português do Brasil, feita pelo **Setor 16**. Na tela-título o jogo volta a
se chamar **Dragon Quest Monsters**, com o logo da abertura japonesa.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

O pacote traz o patch em IPS, o `LEIAME.txt` com todas as instruções e
alguns prints. Nenhum arquivo do jogo é distribuído: você aplica o patch na
sua própria ROM.

## O que foi traduzido

- Todo o texto do jogo: diálogos, menus, itens, golpes e magias,
  personalidades, descrições e mensagens de batalha.
- Menus que são imagem: tela-título, menu de pausa, batalha, fazenda,
  lojas, avaliadora, criador, cofre e as janelas de SIM/NÃO.
- Abertura e tela-título: "LICENCIADO PELA NINTENDO", o logo DRAGON QUEST
  MONSTERS e o crédito da tradução.
- A fonte ganhou á à â ã é ê í ó ô õ ú ç, também em maiúsculas, e o `$`
  da moeda.

O texto foi comparado com o original japonês, que decide o sentido quando o
inglês diverge. Os nomes dos monstros ficam em inglês, e os créditos finais
não foram traduzidos. As decisões de tradução e as adaptações estão na
seção 5 do [LEIAME.txt](LEIAME.txt).

## Como aplicar

Você precisa da ROM **Dragon Warrior Monsters (USA, Europe) (SGB Enhanced)**:

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`.gbc`, 2.097.152 bytes) | `E56C35B1` | `728e458d4b13cdc8a0026dc28c5a14f1d72d9da4` |
| Traduzida v1.1 | `646C6C77` | `781ff361acbf2e4d47d789ad74843b88f1e3a8bd` |

Aplique o `.ips` com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador), o Lunar IPS ou o Flips. O passo a passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude (Anthropic):** engenharia reversa e ferramentas; harmonização
  dos termos; conferência dos apontamentos dos revisores contra o japonês e
  revisão; propostas de adaptação.
- **DeepSeek:** rascunho da tradução dos lotes, comparação de cada lote com
  o japonês e segunda opinião.
- **Kimi (pelo OpenCode):** varredura da ROM atrás de texto que ficou em
  inglês.
- **Revisão humana (Setor 16):** todas as decisões de adaptação e de nomes,
  a revisão e os testes no aparelho.

A revisão em jogo **não é total**: o jogo ainda não foi zerado com a
tradução. Achou um erro? [Abra uma issue](../../issues) dizendo onde foi e,
se puder, com um print.

## Créditos

- **Setor 16:** direção do projeto, revisão, adaptação e testes.
- **Lohan / Evil Darkness:** tradução parcial de 2002, consultada como
  comparação.

Quer traduzir o jogo para outra língua? As [notas técnicas](docs/TECNICO.md), em inglês,
explicam o motor de texto, os códigos de controle, a compressão dos
gráficos, os menus que são imagem e os endereços de RAM.

O conteúdo próprio deste repositório está sob a [licença MIT](LICENSE).
Dragon Warrior Monsters e todo o seu conteúdo pertencem aos seus donos
(Square Enix, ARMOR PROJECT e BIRD STUDIO). Esta é uma tradução de fã, sem
fins lucrativos e sem relação com eles nem com a Nintendo.

---

### English

Brazilian Portuguese translation of *Dragon Warrior Monsters* (Game Boy
Color) by Setor 16, with the script checked against the original Japanese;
the title screen shows *Dragon Quest Monsters*. Monster names stay in
English and the ending credits are not translated. Download the IPS patch
from [Releases](../../releases/latest) and apply it to *Dragon Warrior
Monsters (USA, Europe) (SGB Enhanced)* (CRC32 `E56C35B1`). Made with AI
assistance (Claude for reverse engineering, tools and review; DeepSeek for
draft translation and Japanese comparison; Kimi for a scan of leftover
English) under human direction and review; the game has not been beaten
with the patch yet. No game data is included. Want to translate the game into
another language? See the [technical notes](docs/TECNICO.md).
