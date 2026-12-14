# annamaya-conteudo

Conteúdo que o app **Annamaya** baixa sem precisar de nova versão na loja: as fotos das receitas.

- `conteudo.json`: liga cada id de receita ao endereço da sua foto. O app lê
  `https://raw.githubusercontent.com/brahmanyadevaya/annamaya-conteudo/main/conteudo.json`
- `fotos/`: as fotos (.jpg, 4:3, ~1200 px).
- `docs/FOTOS.md`: passo a passo para adicionar uma foto.

O app só baixa este arquivo; não envia nenhum dado do usuário. Este repositório precisa ficar **público**.
