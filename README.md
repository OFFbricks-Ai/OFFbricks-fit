# OFFspares

O detetive de sets Lego: fotografa as peças extra que sobraram de um set e descobre de que set vieram.

## Como funciona

1. Tiras uma só foto com todas as peças extra espalhadas num fundo liso. A app separa cada peça e envia-a ao [Brickognize](https://brickognize.com), que a reconhece e sugere a cor.
2. A peça é procurada no [Rebrickable](https://rebrickable.com), que devolve as cores em que existe; confirmas a cor.
3. Para cada peça e cor, o Rebrickable diz em que sets ela entra. Os sets que têm mais peças em comum aparecem primeiro; as peças raras pesam mais.

## Peças extra de um set

No separador *Peças extra de um set*, escreves o número do set (ex.: 42141) e a app mostra as peças extra que vêm com ele, segundo o inventário do Rebrickable.

## Chave da API do Rebrickable

É gratuita: em rebrickable.com, no teu perfil, **Settings › API › Generate new API key**.
Na app, toca em ⚙ e cola a chave. Fica guardada só no dispositivo e **não** está no código deste repositório.

## Publicar no GitHub Pages

1. Envia todos os ficheiros desta pasta para a raiz do repositório.
2. Em **Settings › Pages**, escolhe *Deploy from a branch*, ramo `main`, pasta `/ (root)`.
3. Abre o endereço no Chrome e usa *Instalar app* / *Adicionar ao ecrã principal*.

## Nova versão

Altera `APP_VERSION` em `index.html`, o número em `version.json` e o nome `CACHE` em `sw.js`.
A app avisa quem já a tem instalada e propõe atualizar.
