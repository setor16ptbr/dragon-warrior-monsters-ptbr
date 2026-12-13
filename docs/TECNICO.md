# Dragon Warrior Monsters (GBC): notas técnicas

Notas para quem quiser traduzir o jogo para outra língua. Tudo foi levantado na ROM americana por
disassembly e conferido rodando o jogo em emulador, salvo onde diz "a confirmar".

- ROM base: *Dragon Warrior Monsters (USA, Europe) (SGB Enhanced)*, 2 MiB, MBC5 com bateria, CRC32 `E56C35B1`,
  SHA-1 `728e458d4b13cdc8a0026dc28c5a14f1d72d9da4`.
- Comparação: *Dragon Quest Monsters: Terry no Wonderland* (Japão), MBC3, CRC32 `4702C4F1`.
- Endereços no formato `banco:endereço` (como o Game Boy vê, `$4000` a `$7FFF` para os bancos trocáveis) ou como
  deslocamento absoluto no arquivo, com 6 dígitos (`banco * $4000 + endereço - $4000`).
- Valores em hexadecimal.
- Referência externa: as páginas do jogo no Data Crystal (ROM map, RAM map,
  Notes e TBL). A tabela de caracteres de lá é igual à que deduzimos, e os endereços de RAM da seção 10 que vêm de
  lá foram conferidos contra a memória do jogo rodando.

## 1. Motor de texto

| Onde | O quê |
|---|---|
| 00:05B6 | Começa um diálogo. Cada banco de texto tem `LD DE,lista` seguido de `CALL 05B6` |
| 00:05F6 | Copia uma string para o buffer (o laço em 00:0601 lê do banco corrente). Cada banco tem `LD DE,lista` + `CALL 05F6` |
| 00:092F | Mapeia o banco de texto: lê o número do banco no byte `$4000` e guarda em C824. Só dois chamadores (05D4 e 05F6) |
| 00:062F | Leitor por quadro: mapeia C824 e lê o próximo byte |
| 00:0D78 | Lê o parâmetro de um código de controle |
| 00:091A | Endereço do glifo: banco 4F, `$4010 + código * 16` |
| 56:44CE | Tabela de despacho dos códigos E0 a FF (chamada por `rst $10`: H = banco, L = índice da função) |
| C829 / C82A | Linhas e colunas da janela corrente |

Os bancos 01 a 5F (menos 20 e 40) guardam o próprio número no byte `$4000`. É isso que o motor usa para saber
de que banco ler.

No japonês as rotinas equivalentes ficam em 00:0568 e 00:05A7.

## 2. Onde está o texto

- Em cada banco de texto, o endereço passado em `LD DE,nnnn` aponta para uma **lista de tabelas**. A tabela
  escolhida fica em C822.
- Cada tabela é uma lista de ponteiros de 2 bytes (little endian, dentro do próprio banco) para strings.
- Toda string termina em **F0**.
- Na ROM americana são 24 bancos de texto, 62 tabelas e 4.968 entradas (4.392 strings distintas, cerca de 278 KB).
  Várias entradas apontam para a mesma string, e algumas strings são sufixo de outras.
- Neste documento uma tabela é chamada de `banco.índice` (por exemplo 41.5) e uma entrada de `banco.índice:número`.

### Desvios para bancos de reserva

O texto inglês não coube nos bancos onde o japonês estava. Por isso, nos bancos 42, 43, 44, 45, 46, 48, 49 e 4E,
os índices altos são desviados para bancos de reserva (1A, 1B, 1F, 18 e 4F). O desvio é uma rotina com o padrão
`FA 23 C8 FE nn 38 ..`: compara o índice pedido com `nn` e, acima dele, troca de banco.

Por causa disso, algumas tabelas japonesas mudaram de lugar na versão americana: JP 44.1, 47.1, 48.1, 4A.2, 4B.1,
4D.2 e 4E.1 viraram US 1B.1, 21.0, 1F.2, 22.0, 3F.0, 56.1 e 4F.1. Para alinhar US e JP vale comparar o "esqueleto"
de códigos de controle de cada entrada: cerca de 4.389 das 4.968 entradas batem. As diferenças vêm de tabelas com
tamanhos diferentes (41.2, 1F.2, 3F.0, 4C.5 e 4C.6) e do menu de depuração.

### Tabelas que merecem cuidado

| Tabela | O que é |
|---|---|
| 41.0 e 56.0 | Menu de depuração. Não aparece no jogo normal |
| 41.4 | Nomes das famílias de monstros: na ROM americana são códigos de ícone (10 a 18), não texto |
| 41.5 | Nomes dos monstros (9 colunas) |
| 41.6 | Golpes e magias (9 colunas); as entradas acima de 160 repetem itens da 41.8 em maiúsculas |
| 41.7 | Abreviações de 2 letras dos monstros |
| 41.8 | Itens (9 colunas) |
| 41.10 | Personalidades (9 colunas) |
| 41.2 | Rótulos diversos; parte deles só serve de fonte para gráficos (ver seção 7) |
| 4C.5 a 4C.7 | Créditos finais |
| 4D.0 | Texto das famílias (19 colunas) |

## 3. Códigos de controle

Parâmetros (bytes que vêm depois do código): E8 leva 2; E9, F8, F9, FB e FC levam 1. Os outros não levam nenhum.

| Código | Função |
|---|---|
| E0 a E6 | Iguais a FF (pergunta sim/não) |
| E7 | Variante da pergunta (FF com C83C = 1) |
| E8 xx yy | Põe o cursor numa posição |
| E9 xx | Efeito sonoro |
| EA / EB | Voz do texto (som das letras; C840 = 5B / 5A) |
| EC | Espera conforme a velocidade de mensagem escolhida no menu (06 0C 14 1A 20 28 30; a velocidade 7 é manual, como FA F7) |
| ED | Começo de mensagem de batalha (liga o bit 7 de C826) |
| EE | Redesenha e rola a linha |
| EF | Nova linha (rola se estiver na última) |
| F0 | Fim da string (ou volta de uma string inserida) |
| F1 | Quebra simples, sem rolar (janelas fixas) |
| F2 | Limpa a janela e volta ao topo |
| F3 | Cursor ao topo sem limpar |
| F4 / F5 | Texto rápido desliga / liga |
| F6 | Nome do herói (8 bytes a partir de CA42) |
| F7 | Espera o botão |
| F8 xx | Velocidade do texto |
| F9 xx | Insere uma string variável de C180 + xx (nome de monstro, item, número); com C88A = 0B, lê da ROM em 0D8A |
| FA | Mostra a seta na próxima espera |
| FB xx | Espera com tempo |
| FC xx | Pausa com tempo (batalha) |
| FD / FE | Liga / desliga o bit 0 de C826 |
| FF | Pergunta sim/não |
| 8D / 8E | Sinais de dakuten sobrepostos, herança do japonês |

Padrões que o inglês usa e que vale copiar:

- `EF EE` quebra a linha num diálogo com rolagem.
- `FA F7` espera com a seta antes de continuar.
- Numa fala de várias páginas, o fim de cada página segue a mesma sequência do inglês (`FA F7` e depois
  `EF EE`). Uma página com estrutura diferente pode escrever uma linha por cima da outra ao rolar.

## 4. Tabela de caracteres e fonte

### Tabela da ROM americana

| Códigos | Caracteres |
|---|---|
| 00 a 09 | 0 a 9 |
| 24 a 3D | A a Z |
| 3E a 57 | a a z |
| 5C 5E 5F 60 61 | `'` `,` `.` `;` `‥` |
| 62 | espaço |
| 63 64 65 | `!` `?` `"` |
| 66 a 71 | contrações ('l 't 's 'r 'm 'y 'v 'd 'e 'c 'n 'T) |
| 96 97 9B 9C 9D 9E 9F | `[` `]` `・` `-` `~` `/` `*` |
| A0 A1 A2 A3 A4 | `(` `)` `+` `:` `…` |
| A5 / A6 | "Lv" e "Ex" num tile só |
| A7 a B5 | ícones, setas, zZ e © |
| B6 | `&` |
| 10 a 18 | ícones (famílias de monstros) |

A tabela do Data Crystal é igual a esta.

### Onde fica a fonte

- A fonte do diálogo está **sem compressão** no banco 4F, em `$4010` (deslocamento 0x13C000 + 0x10): 1 tile 2bpp
  de 16 bytes por código, com o tile = código + 1.
- O motor copia o glifo de cada letra para a VRAM na hora de escrever (seção 5). Por isso uma letra nova desenhada
  na fonte aparece em todo diálogo sem mexer em mais nada.
- Os códigos 72 a 8B não são usados pelo inglês. Nesta tradução eles receberam:

| Código | Letra | Código | Letra | Código | Letra |
|---|---|---|---|---|---|
| 72 | á | 7B | õ | 84 | Í |
| 73 | à | 7C | ú | 85 | Ó |
| 74 | â | 7D | ç | 86 | Ô |
| 75 | ã | 7E | Á | 88 | Õ |
| 76 | é | 7F | À | 89 | Ú |
| 77 | ê | 80 | Â | 8A | Ç |
| 78 | í | 81 | Ã | 8B | $ |
| 79 | ó | 82 | É | | |
| 7A | ô | 83 | Ê | | |

- Desenho dos acentos em 8x8:
  - Minúsculas a, e, o, u: acento nas linhas 0 e 1, linha 2 vazia, letra inteira nas linhas 3 a 7. Com o acento
    encostado na letra, o "ó" lia como "ú".
  - Maiúsculas: acento nas linhas 0 e 1 e corpo de maiúscula com 5 linhas (2 a 6), com a base na linha 6, a mesma
    das outras maiúsculas. Para caber, o corpo perde uma linha repetida (no A, uma das pernas; no E, I, O e U, um
    trecho do meio) em vez de descer: com corpo de 6 linhas (2 a 7) a letra ficava uma linha abaixo das vizinhas.
    O corpo é largo, de maiúscula, e não a letra estreita da fonte americana, para não ler como minúscula. O agudo
    e o grave das maiúsculas têm 3 pixels, como o agudo das minúsculas; com 2 pixels o Á lia como A.
  - Ç maiúsculo: C de 6 linhas (0 a 5) e cedilha nas linhas 6 e 7. O C não desce; só a cedilha passa da base.
- As contrações (66 a 71) podem ser abandonadas numa tradução que não as use.

### Outras fontes

- A fonte dos menus é outra: o bloco comprimido 2E:30, carregado em VRAM 9000, com ids iguais aos códigos da
  fonte do texto (dígitos, A-Z, a-z).
- As telas de menu usam ainda conjuntos de letras próprios (seção 8).
- A tela do título não carrega os tiles de acento.

## 5. Limites e o que acontece ao passar deles

- **Diálogo com rolagem:** 18 colunas e 2 linhas por espera. Medido no jogo, em C829/C82A. Vale para as tabelas
  1B.1, 1F.2, 21.0, 22.0, 3F.0, 41.2, 42.0 a 49.0, 4A.x, 4B.0, 4E.0, 4F.1, 59.0 e 59.2.
- **Janelas fixas:**
  - 18 x 2: batalha 41.13, 41.14 e 4C.0 a 4C.5 (4C.3 tem 15 x 2); também a 41.9.
  - 18 x 3: descrições 56.1 e 4D.1.
  - Outras: 41.11 17 x 4; 41.12 15 x 2; 4C.6 19 x 10; 4C.7 14; 4D.0 19; 59.1 16 x 2; 59.3 13.
  - A confirmar: nas janelas fixas, o limite usado é o maior tamanho do inglês, não foi medido na tela.
- **Nomes:**
  - 9 colunas: monstros, golpes, itens e personalidades (41.5, 41.6, 41.8, 41.10).
  - 41.1 tem 8; 41.3 tem 4; 41.7 tem 2.
- **Variáveis:**
  - `F6` (herói) ocupa o tamanho do nome escolhido, até 8.
  - `F9` pode trazer um nome de até 9 colunas.
  - Uma linha com texto fixo e uma variável tem de caber com o maior nome possível. Exemplo: 15 colunas de texto
    mais um nome de 9 não cabem em 18.

**O que acontece ao passar:**

- O motor grava cada glifo num tile próprio da VRAM, em sequência: tile = base + linha * colunas + coluna.
- Numa caixa de diálogo, os 36 tiles (18 x 2) ficam nos ids B0 a D3 da área 8800-8FFF.
- Uma letra além da coluna 18 cai na linha de baixo. Na última linha, cai em D4 e depois.
- D4 em diante são letras de menu (Y, E, S, G, L, V, H, M, P...). O texto estourado desenha por cima delas, e o
  defeito aparece em outra tela, mais tarde. Exemplo: o YES de uma pergunta vira "!ES", ou o ITEM do menu vira
  "IT!M".
- Só volta ao normal quando o jogo recarrega aquele conjunto (por exemplo, ao trocar de área).
- Antes de inserir o texto, simule a tela: conte colunas por linha, com as variáveis no tamanho máximo, e confira
  que cada página tem a estrutura de rolagem do original. Medido assim, o inglês tem só 5 falas que passam do
  limite (duas com 19 colunas contando o nome do herói e três do tutorial com 3 linhas).

## 6. Gráficos comprimidos

**Rotina de carga** (00:1577, corpo em 00:1589):
- `DE` = banco em D e índice em E; `HL` = destino na VRAM.
- No banco, a tabela de ponteiros começa em `$4001`, com 2 bytes por entrada.
- Cada entrada é `[tamanho da saída, 2 bytes][byte de escape][fluxo]`.

**Formato do fluxo** (tipo LZ77):
- Byte diferente do escape: literal.
- Escape + `lo` + `x`: cópia de `(x & 15) + 4` bytes da posição **absoluta** `((x >> 4) << 8) | lo` dentro da
  própria saída, byte a byte (a cópia pode sobrepor a si mesma).
- Se `(x & 15) + 4` der 19, o comprimento é o byte seguinte + 19.
- Origem ainda não escrita: o jogo subtrai $1000. Se cair antes do início da saída, escreve 0; senão, lê de lá.
  Uma cópia que passa de $FFF repete o começo da saída.

**Armadilha: a soma do comprimento estendido é feita em 8 bits** (00:15BB, `add a,$13`, contador em FFAF):
- Uma cópia acima de 255 bytes dá a volta, e 0 vale 256.
- Um compressor que aceite cópias de até 273 bytes (19 + 254) produz blocos que um descompressor ingênuo lê certo,
  mas que o jogo lê errado.
- No jogo, a saída encurta e os tiles seguintes caem fora do lugar. Aparece como quadrados vazios no lugar das
  letras de um menu.
- Limite as cópias a 255 e faça o descompressor de conferência dar a volta como o jogo. Nenhum bloco do inglês usa
  cópia acima de 255.

**Organização:**
- Bancos gráficos: 23 a 3F, 5A e 5B. Os bancos 50, 51, 56 e 28 também têm blocos soltos.
- Em cada banco, 29 de 30 entradas terminam exatamente onde a seguinte começa. Um bloco que cresce não cabe no
  lugar: grave na cauda livre do banco (ou num banco livre) e atualize o ponteiro em `$4001`.
- Fora a fonte do diálogo, não há tiles sem compressão. Para achar texto em imagem é preciso descomprimir todos os
  blocos e olhar, ou fotografar as telas rodando.

**Exemplos:**
- 2E:30: fonte do menu.
- 2E:0: YES, G, L, V, H, M, P e símbolos, em 8D00.
- 2E:14 a 2E:19: conjuntos de letras das telas da vila, com muitos kana de sobra do japonês.
- 5B:20 e 5B:21: logo do título.

## 7. Janelas e menus que são imagem

Muitos rótulos de menu não estão nas tabelas de texto: são tilemaps que apontam para tiles de letras carregados
de blocos comprimidos. Traduzir esses rótulos é trocar ids no tilemap e, quando falta letra, desenhar a letra num
tile livre do conjunto da tela.

**Formato de uma janela:**
- `x y`, depois a borda de cima `fa ef.. fb`.
- Linhas de conteúdo `d8 fe <ids> ff`, borda de baixo `d8 fc ee.. fd`, fim `d9`.
- A primeira coluna de conteúdo é a do cursor (E0 = vazio).
- A largura vem dos dados: o rótulo traduzido tem a largura do original, a menos que se refaça a janela.

**Ids na VRAM numa tela de menu:**
- D0 a FF: bloco 2E:0, em 8D00. D4 Y, D5 E, D6 S, DD G, DE L, DF V, E1 H, E2 M, E3 P, E4 `:`, E5 `/`, E6 `*`;
  E8 e E9 são cursores; bordas; F0 a F9 são dígitos.
- 80 a AF: conjunto de letras da tela, em 8800.
- B0 a D3: área do texto do diálogo (seção 5).

**Conjuntos por tela:**
- 2E:14: loja.
- 2E:15: cofre.
- 2E:16: fazenda.
- 2E:17 e 2E:18: criador.
- 2E:19: avaliadora.
- Pausa, status e plano de batalha usam um conjunto do banco 07 carregado de 2E:0D. Nesta tradução ele foi
  trocado por um conjunto novo: as cargas `11 0D 2E` passaram a apontar para outro bloco. O conjunto não tinha
  espaço para tudo: o I das linhas do banco 07 passou a vir do 2E:0 (D4, que já desenha I desde a troca do YES
  por SIM), e os tiles liberados receberam Ã e Ó inteiros (acento nas linhas 0 e 1, corpo de 5 linhas na mesma
  base das outras letras, como na fonte do diálogo). Daí saem MÃE, PRÓX NV e os NÃO do banco 07.
- Os slots com kana não são usados pelo inglês e servem de lugar para letras novas.
- Regiões dinâmicas, que não podem receber letra fixa:
  - lista QUEM da fazenda, em 80 a 8F;
  - janela de gravar do criador, em A0 a AF (e DA a DC, ícones);
  - listas da avaliadora, em 70 a 9E, e uma caixa em A4 a AF.

### Cópias por área

O mesmo menu aparece em vários bancos. É preciso traduzir todas as cópias, senão a palavra volta ao inglês numa área.

- **Vila:** os bancos 09, 0A e 12 têm cópias iguais da mesma biblioteca de janelas (loja, cofre, fazenda, criador,
  avaliadora, SIM/NÃO).
- **Loja:** COMP/VEND/SAIR. A janela tem 5 colunas de letra, e o conjunto 2E:14 é carregado pela própria tela.
- **Batalha** (bancos 50 e 51, com cópia no 59):
  - As letras de LUTAR, ITEM, PLANO, FUGA, da escolha de alvo e do recrutamento vêm de uma tabela de strings do
    banco 55 (55:48A9, lida por 55:486D com C822 = 3, área 1548C6 a 154922 no arquivo).
  - Essas letras são desenhadas com a fonte do texto direto na VRAM pelas rotinas 55:4774 a 55:4813, chamadas por
    `21 nn 55 d7` (entradas 5 a 12).
  - Destinos por índice: 1 em 97C0 (ids 7C a 7F); 9 em 8800 (80 a 8B); 3 em 8850 (85 a 98); 2 e 4 em 8800 (80 a 84);
    6 em 8850; 7 em 8860; 10 em 8820. Os ids 85 a 8B são comuns aos índices 9 e 3.
  - Dá para trocar as strings no lugar, com o mesmo tamanho, e ajustar as linhas das janelas nos três bancos.
  - Os índices 0, 5 e 8 são restos do japonês.
- **SIM/NÃO:**
  - YES é `e0 d4 d5 d6` em todos os bancos. Com o D4 redesenhado como I, SIM vira `e0 d6 d4 e2` (S, I, M).
  - O NO usa ids do conjunto de cada tela:
    - `9d 9c` na fazenda e no criador;
    - `a8 a7` na loja;
    - `a8 a9` na tela de levar o monstro depois da luta (banco 18, bloco 3F:3);
    - `e5 e6` no diálogo (banco 56, bloco 56:10 de 2 tiles, carregado em 8E50 por `11 0a 56 21 50 8e` em 56:48A1);
    - `31 32` na confirmação da tela de dar nome ao monstro (bancos 09, 0A e 12; janela 09:6EB0, desenhada em
      09:6775). A tela (09:617D) carrega 2E:1E em 9000 (ids = códigos da fonte), 2E:1F em 8800 e 2E:20 em 8A00.
      Apontando a carga 09:61E2 para uma cópia do 2E:1F com Ã no id 81 (e Ê no 83), o NÃO vira `e0 31 81 32`.
  - Recrutamento (levar o monstro ou mandá-lo à fazenda, bancos 50 e 51): a janela `e0 9d 9e e0` usa o bloco 51:12
    (U, N, O), carregado em 89C0 por `21 c0 89 11 12 51 cd 77 15`.
  - Tutorial de batalha (banco 59, janela 59:5F1C): usa o layout japonês はい/いいえ (`e0 d4 e0 d5` / `e0 d5 d5 d6`),
    que no inglês ficou " Y E" / " EES". Como essa tela não carrega 51:12, as letras do NÃO precisam ser copiadas para
    tiles livres por um gancho na rotina da tela (59:4F8E).
  - As cópias da mesma janela em 50:7177, 51:6E53 e 59:6332 não têm referência no próprio banco.
- **Banco 15** (título, modo VS, união por cabo):
  - Tilemaps com a fonte 2E:30 em 9000 (ids = códigos da fonte) e 2E:31 em 8800.
  - Cinco cargas `11 1f 2e 21 00 88` leem o 2E:31; para ter Ã e Ê nessas telas, aponte-as para uma cópia do bloco
    com as letras novas.
  - As telas de cabo não foram testadas.
- **Lista de portões:** não é texto. A rotina 09:5FA2 lê um byte por portão: FF imprime uma entrada vazia com
  largura 9; os outros carregam a imagem 56:(0F + n), de 9 tiles com o nome e o `:` já desenhados, pela tabela
  09:5FE4. A tabela 41.2:095 a 110 traz os nomes, mas o jogo mostra as imagens.
- **Ficha do monstro:** a palavra "family" é escrita instrução a instrução em 07:6DF8 (28 bytes). Para uma palavra
  de outro tamanho, troque por um laço que copie a string.
- **FIELD:** bloco 28:1F, carregado em 8900 por 19:43AE; os tiles 22 a 24 (ids A6 a A8) são 3 sprites 8x8 do
  metasprite 04:404E.
- **SKILLS:** bloco 2E:38 em 8A50 (12:63BD).

### Título, logo e tela da Nintendo

- **Tela da Nintendo:** rotina 5F:4455, bloco 56:0E em 9000, mapa 5F:669D, linha 8.
- **Título:**
  - 5F:45C0 carrega 5B:20 em 9000 (ids 00 a 7F) e 5B:21 em 8800 (80 a DF).
  - Desenha o mapa 5F:6583 com a rotina 5F:4263 (2 bytes de deslocamento em 9800, linhas separadas por D8, fim D9).
  - Pinta com a paleta 5. Logo nas linhas 6 a 11, copyright nas 15 e 16.
- **Logo piscando:** passada em 5F:4580 (mapa 5F:64F1), com os mesmos blocos.
- **Cargas do logo:** 5F:4586, 458F, 45D4 e 45DD. Para mudar o logo, grave blocos novos num banco livre e aponte
  essas cargas para eles.
- **Logo japonês:**
  - É a mesma tela, com a mesma rotina (JP 5F:44DB a 44F3), os mesmos blocos 5B:20 e 5B:21 e mapa em 5F:639A.
  - Fica 3 pixels mais alto que o americano. O selo MONSTERS e o ® ficam onde estão.
- **Texto novo no título:**
  - As linhas 12 e 13 do mapa estão livres, entre o selo e o copyright.
  - O título não carrega a fonte do texto: letras novas têm de vir como tiles próprios. Nesta tradução foram 26
    tiles em 8E00, ids E0 a F9, copiados por um gancho em 5F:45E6.

## 8. Texto fora das tabelas

Encontrado varrendo a ROM inteira atrás de sequências de letras fora das 4.968 entradas:

- **Banco 15:** tilemaps de tamanho fixo, com E0 = vazio. Exemplos:
  - 056464 NEW GAME, 05648D CONTINUE, 0564C1 VS MODE, 0564DB BREEDING, 056752 MASTER;
  - 0568A5 FIGHT, 0568B9 PRIZE, 0568CD EXIT, 0568ED BREED, 056901 CHECK.
  - Grades de entrada de nome em 056532 a 0565DA e 056630 a 056684.
- **Banco 59:** grades de entrada de nome em 166369 a 1663B7, 16652F e 1665C2 a 166616. Os textos do tutorial do
  banco 59 estão nas tabelas, e só aparecem lendo o parâmetro do FB corretamente.
- **Bancos 50, 51 e 5F:** alfabetos A-Z a-z em sequência (grades de nome e fontes de outras telas; a confirmar qual
  tela usa cada um).
- **Banco 55:** as letras do menu de batalha (seção 7).
- **Banco 14** (0505A2 a 05076A): rótulos de 4 letras de 8 em 8 bytes. Parecem nomes internos de gráficos; a
  confirmar se aparecem na tela.
- **Grade de nome:** a tela de dar nome ao monstro (09:617D, com cópias nos bancos 0A e 12) carrega 2E:1E em 9000,
  com ids iguais aos códigos da fonte, além de 2E:1F em 8800 e 2E:20 em 8A00 (ver SIM/NÃO na seção 7).

## 9. Espaço livre e realocação

- **16 bancos inteiros zerados** na ROM americana: 60, 64, 67, 69 a 77, 79, 7A, 7C, 7E e 7F (256 KB).
- **Sobras zeradas** no fim dos bancos de texto.
- **Banco 0:** bytes FF livres em 00F0 (16 bytes) e 3FE8 (24 bytes).
- **Banco 5F:** cauda livre, usada aqui para os mapas novos do título.

**Como reinserimos o texto:**

1. Por banco: as strings são regravadas na ordem original e os ponteiros recalculados, reaproveitando string
   igual ou sufixo onde o original já fazia isso.
2. **Ponteiro longe** para o que não cabe no banco:
   - O ponteiro na tabela fica abaixo de `$4000` e aponta para um registro de 3 bytes `[banco, lo, hi]`, em
     `valor + $4000` do mesmo banco.
   - Dois ganchos no banco 0 resolvem o registro:
     - O fim de 00:092F (em 00:094F, `f1 ea 00 21 c9` vira `f1 c3 f0 00 00`) salta para 00F0. Ali uma rotina testa
       D < $40, lê o registro e troca C824 e DE.
     - A cópia de string em 00:0601 salta para 3FE8. Ali uma rotina copia do banco de C824 e volta ao banco
       original.
3. Recalcular o checksum global do cabeçalho.
4. Conferência: reinserir o próprio inglês pelo mesmo caminho tem de dar a ROM original byte a byte.

## 10. Endereços de RAM

| Endereço | O que é | Conferência |
|---|---|---|
| C822 | Tabela de texto escolhida | disassembly |
| C824 | Banco de texto corrente | disassembly |
| C826 | Bits de estado do texto (bit 7 = mensagem de batalha, bit 0 = FD/FE) | disassembly |
| C829 / C82A | Linhas / colunas da janela corrente | medido no jogo |
| C840 | Voz do texto | disassembly |
| C180 + xx | Strings variáveis do F9 | disassembly |
| CA42 | Nome do herói (8 bytes) | disassembly |
| C88A | Modo de jogo (0A = tutorial de batalha; 0B muda a fonte das variáveis do F9) | disassembly e emulador |
| C968 | Tipo de mapa (lista no Data Crystal) | conferido em saves: 02 na loja do bazar, 57 num labirinto, 0D numa sala de portão |
| C969 | 01 dentro de um portão, 00 fora | conferido |
| C935 / C939 | Portão e andar atuais | do Data Crystal, sem conferência independente |
| C96D | Portão de destino | do Data Crystal, sem conferência |
| CA4B (3 bytes) | Ouro | conferido |
| CAC1 + 149 * n | Ficha de cada monstro (byte 01 em diante: nome de 8 bytes...) | nome conferido; o byte 00 vale 02 nos saves, e o Data Crystal diz 01 = tem dados (a confirmar) |

**Ao testar com save state:** carregar um estado salvo não recarrega a VRAM. Para ver um gráfico novo, chegue à tela
a partir do boot ou de um save normal do jogo.

## 11. A confirmar

- Limites das janelas fixas e dos nomes: o teto usado é o maior tamanho do inglês, não medido na tela.
- Se as letras soltas do banco 14 aparecem na tela.
- Qual tela usa cada alfabeto dos bancos 50, 51 e 5F.
- O sentido da janela de 50:6F1A (`9a 82 9b 82` / `92 93 94 84 9c`), aberta logo depois do menu de batalha.
- Linhas do banco 59 com ids 7C a 8B misturados a 6C-6F e 9B-9D (59:5EAB, 5EC7, 5F4C, 5F5C, 5F6C): não formam
  palavra nem no inglês.
- Se o id AA está livre na tela de levar o monstro depois da luta (banco 18).
- O byte 00 da ficha do monstro.
- As telas do banco 15 que só abrem com o cabo link.
