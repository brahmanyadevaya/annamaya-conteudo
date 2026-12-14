# Como adicionar uma foto de receita no Annamaya

O app lê o arquivo `conteudo.json` deste repositório (até uma vez por hora, quando é aberto) e mostra a foto no lugar do prato dos seis sabores. Não precisa publicar versão nova na loja.

> O repositório **precisa estar público**. Se estiver privado, o app não consegue baixar nada.

## Passo a passo (pelo navegador do computador ou do celular)

### 1. Prepare a foto
- Fotografe na **horizontal** (proporção 4:3), com luz natural. O app recorta em 4:3.
- Reduza para cerca de **1200 px de largura** e até **300 KB** (no celular, qualquer app de "redimensionar foto" serve; no computador, o Paint ou o site squoosh.app).
- Salve em **.jpg** com o nome igual ao **id da receita** (tabela abaixo), tudo minúsculo e sem acento. Exemplo: `kitchari.jpg`.

### 2. Envie a foto para a pasta `fotos`
1. Abra o repositório no GitHub e entre na pasta **fotos**.
2. Clique em **Add file** > **Upload files**.
3. Arraste o arquivo (ex.: `kitchari.jpg`).
4. Clique em **Commit changes**.

### 3. Ligue a foto à receita no `conteudo.json`
1. Volte à página inicial do repositório e abra **conteudo.json**.
2. Clique no **lápis** (Edit this file).
3. Ache a linha da receita, que hoje está vazia:
   ```json
   "kitchari": "",
   ```
   e coloque o endereço da foto entre as aspas:
   ```json
   "kitchari": "https://raw.githubusercontent.com/brahmanyadevaya/annamaya-conteudo/main/fotos/kitchari.jpg",
   ```
   Só muda o final (`kitchari.jpg`) de uma receita para outra.
4. Clique em **Commit changes**.

Pronto. Em até 1 hora os aparelhos baixam a novidade (ou na hora, se a pessoa fechar e abrir o app depois desse prazo).

### Cuidados para não quebrar o arquivo
- Mantenha as **aspas** e a **vírgula** no fim de cada linha, menos na última linha de dentro de `"fotos"`.
- O endereço tem que começar com `https://`. Linhas vazias (`""`) são ignoradas pelo app, então pode deixá-las assim até ter a foto.
- Se errar uma vírgula, o app simplesmente continua usando as fotos da última vez que deu certo. Para conferir, cole o conteúdo em jsonlint.com.
- Para tirar uma foto, volte a linha para `""`.

### Trocar uma foto
Envie um arquivo novo com **outro nome** (ex.: `kitchari-2.jpg`) e atualize a linha no `conteudo.json`. Usar outro nome evita que aparelhos fiquem mostrando a foto antiga guardada em cache.

## Ids das receitas

| id (nome do arquivo) | Receita |
|---|---|
| `kitchari` | Kitchari de mung dal |
| `dal-tadka` | Mung dal com tadka |
| `arroz-jeera` | Arroz com cominho |
| `masur-palak` | Lentilha vermelha com espinafre |
| `chana` | Grão-de-bico ao tempero sāttvika |
| `abobora-ghee` | Abóbora com ghee e cominho |
| `raita` | Raita de pepino com hortelã |
| `abobrinha-coentro` | Abobrinha com coentro |
| `chuchu-coco` | Chuchu com coco (poriyal) |
| `raizes-assadas` | Cenoura e batata-doce assadas |
| `bhindi` | Quiabo refogado |
| `couve-gengibre` | Couve com gengibre |
| `sopa-abobora` | Sopa de abóbora e gengibre |
| `mandioca-ghee` | Mandioca dourada no ghee |
| `mingau-aveia` | Mingau de aveia com maçã e cardamomo |
| `maca-cozida` | Maçã cozida com cravo e canela |
| `leite-dourado` | Leite dourado |
| `kheer` | Arroz-doce com cardamomo |
| `sopa-lentilha` | Sopa de lentilha e cenoura |
| `lassi-manga` | Lassi de manga |
| `salada-grao` | Salada morna de grão-de-bico |
| `chutney-coentro` | Chutney de coentro e coco |

Receita nova no app (numa versão futura) ganha um id novo: basta acrescentar uma linha com ele no `conteudo.json`.

## Campo "aviso"
O `conteudo.json` também tem `"aviso"` (até 280 caracteres), reservado para um recado curto. **A versão 1.0.0 do app ainda baixa esse campo mas não o mostra em nenhuma tela**; ele só passa a aparecer quando uma versão futura incluir esse recado.
