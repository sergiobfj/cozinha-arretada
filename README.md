# Cozinha Arretada

Jogo cooperativo de cozinha feito em Unity para PC (Windows), baseado no projeto
do curso Kitchen Chaos, do Code Monkey.

Time: Everton Juan, Gabriel Lemos, igor, Luan Felipe e Sergio.

> O projeto Unity ainda não está no repositório. Ele entra pelo card
> "Importar e rodar o projeto base do Kitchen Chaos".

## Pré-requisitos

- **Git** 2.40 ou mais novo: <https://git-scm.com/download/win>
- **Git LFS** (já vem no instalador do Git para Windows; confira com `git lfs version`)
- **Unity Hub**: <https://unity.com/download>
- **Unity Editor**: ver a seção abaixo

### Versão do Unity (proposta)

**Proposta: Unity 6.7 LTS**, com o mesmo patch para todo o time (ex.: `6.7.0f1`).
O patch oficial é o que estiver em `ProjectSettings/ProjectVersion.txt`.

- O Kitchen Chaos base foi feito em **Unity 2022.2** (versão Tech Stream, sem suporte).
- A 6.7 LTS é a LTS atual (dezembro de 2026) e tem suporte longo.
- A validação do upgrade (abrir o projeto base na 6.7, dar Play, conferir o Console)
  fica para o card "Importar e rodar o projeto base do Kitchen Chaos".
  Se o upgrade travar, o time decide outra versão e este trecho é atualizado.

## Como clonar

Rode uma vez por máquina, antes do primeiro clone:

```bash
git lfs install
```

Depois:

```bash
git clone https://github.com/sergiobfj/cozinha-arretada.git
cd cozinha-arretada
git lfs ls-files   # lista os binários baixados pelo LFS
```

Se um `.png` ou `.fbx` abrir como um texto curto começando com
`version https://git-lfs.github.com/spec/v1`, o LFS não baixou o arquivo.
Rode `git lfs pull`.

## Como abrir no Unity

1. No Unity Hub, instale a versão do time (aba Installs).
2. Aba Projects > Add > Add project from disk > selecione a pasta do repositório.
3. Abra sempre com a versão do time. Se o Hub oferecer upgrade de versão, recuse
   e avise o time.

### Configurações obrigatórias do editor

Em **Edit > Project Settings**:

- **Editor > Asset Serialization > Mode: Force Text**
  Cenas, prefabs e assets ficam em texto (YAML). Assim o git consegue comparar e
  mesclar mudanças.
- **Version Control > Mode: Visible Meta Files**
  Cada arquivo em `Assets/` tem um `.meta` com o GUID dele. O `.meta` vai sempre
  junto no commit; sem ele as referências quebram na máquina dos outros.

## Merge de cenas e prefabs (UnityYAMLMerge)

O `.gitattributes` manda arquivos `.unity`, `.prefab` e `.asset` para o
UnityYAMLMerge, que mescla conflitos entendendo a estrutura do Unity. Cada dev
configura uma vez por máquina, no Git Bash, trocando `<versao>` pela versão
instalada:

```bash
git config --global merge.unityyamlmerge.name "Unity SmartMerge"
git config --global merge.unityyamlmerge.driver "'C:/Program Files/Unity/Hub/Editor/<versao>/Editor/Data/Tools/UnityYAMLMerge.exe' merge -p %O %B %A %A"
git config --global merge.unityyamlmerge.recursive binary
```

Sem essa configuração o git usa o merge normal: nada quebra, só os conflitos em
cenas ficam mais difíceis de resolver. Ao trocar a versão do Unity, atualize o
caminho.

## Regras de assets

- **Músicas e assets sem licença nunca entram no git.** O repositório é público.
  Esses arquivos ficam no Google Drive do projeto e, na máquina de cada um, na pasta
  `Assets/_Local/`, que o `.gitignore` ignora.
- **Nada versionado pode referenciar `Assets/_Local/`.** Se uma cena ou prefab
  apontar para um arquivo dessa pasta, a referência aparece como Missing para o
  resto do time.
- **Extensões sempre em minúscula** (`.png`, não `.PNG`). O LFS identifica os
  binários pela extensão; no Windows a diferença passa despercebida, em outros
  sistemas o arquivo cai no git normal.
- **Binários vão para o LFS automaticamente** (modelos, texturas, áudio, vídeo,
  fontes, zip), pelas regras do `.gitattributes`. Tipo novo de binário? Adicione a
  extensão no `.gitattributes` **antes** de commitar o primeiro arquivo dela.
- Arquivos `.unitypackage` não são versionados: importe o pacote e commite o
  conteúdo importado.

## Fluxo de trabalho

- **1 card = 1 branch = 1 PR.** Nome da branch com o tipo e o assunto, ex.:
  `feat/balcao-de-corte`, `fix/colisao-player`.
- Commits em conventional commits: `feat:`, `fix:`, `chore:`, `docs:`.
- A `main` é protegida: ninguém commita direto, merge só por PR com 1 aprovação.
- Coloque o link do PR no card do Trello.

## Limites do GitHub (plano Free)

- **Git LFS:** 10 GiB de armazenamento e 10 GiB de banda por mês, na conta dona do
  repositório. A banda conta cada download de LFS (clone, pull, fork de qualquer
  pessoa, já que o repo é público). Se estourar sem forma de pagamento cadastrada,
  o LFS fica desativado até o mês seguinte. Evite binários enormes e versões
  repetidas do mesmo asset.
- **Repo privado:** no plano Free, proteção de branch e rulesets só funcionam em
  repositório público. Se o repo virar privado, proteger a `main` exige GitHub Pro,
  Team ou organização paga. Hoje o repo segue público e as músicas ficam fora dele.
