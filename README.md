# STANTON GLASS SENTINEL

> **Dados da comunidade — NÃO OFICIAL.** Este repositório não tem nenhum vínculo com a
> Cloud Imperium Games (CIG) nem com a Roberts Space Industries (RSI) e não é endossado por
> elas. Star Citizen®, Squadron 42®, Roberts Space Industries® e Cloud Imperium® são marcas
> da Cloud Imperium Rights LLC / Cloud Imperium Rights Ltd. Todo o conteúdo do jogo pertence
> aos seus donos. Se você representa a CIG e quer algo removido, abra uma issue.
>
> *Community data — UNOFFICIAL. Not affiliated with or endorsed by Cloud Imperium Games or
> Roberts Space Industries. All game content belongs to its owners. If you represent CIG and
> want anything removed, please open an issue.*

O **DataCore inteiro** e o **`global.ini` de todos os idiomas** de cada build de
**Star Citizen**, LIVE e PTU, extraídos do `Data.p4k` e publicados como JSON legível para
qualquer pessoa montar o que quiser: sites, ferramentas, planilhas, comparações entre patches.

Mantido por [STANTON BEACON](https://stanton-beacon.com).

## Estrutura

```
LIVE/
  ATUAL                          ← nome da pasta da versão LIVE em uso
  4.10.3-LIVE.13220821/          ← <versão>-<canal>.<changelist>
    manifest.json                ← build, data do Data.p4k, contagens
    libs/foundry/records/…       ← um JSON por registro do DataCore
    Data/Localization/<idioma>/global.ini
PTU/
  ATUAL                          ← nome da pasta da versão PTU em uso
  5.0.0-PTU.13350365/            ← mesmo formato
```

- **Caminhos originais preservados.** Os registros se referenciam por caminho relativo
  (`file://./../../libs/foundry/records/…`); dentro da pasta da versão essas ligações
  resolvem sem nenhuma conversão.
- **Saída determinística.** O mesmo build gera bytes idênticos, então `git diff` entre duas
  pastas mostra só o que mudou no jogo.
- **Bytes intactos.** `.gitattributes` desliga a conversão de fim de linha (`* -text`).

## Como foi extraído

[StarBreaker](https://github.com/diogotr7/starbreaker), no PC de um jogador, com o jogo fechado:

```
starbreaker dcb extract --p4k <Data.p4k> -o <saída> --format json
starbreaker p4k extract --p4k <Data.p4k> -o <saída> --filter "**/Localization/**/global.ini"
```

Só leitura do `Data.p4k`. Nada de texturas, modelos ou áudio.

## Usando

O repositório é grande (vários GB por versão). Para baixar só uma versão:

```
git clone --filter=blob:none --sparse https://github.com/piquibr/stanton-glass-sentinel
cd stanton-glass-sentinel
git sparse-checkout set LIVE/4.10.3-LIVE.13220821
```

No Windows, ative caminhos longos antes de clonar: `git config --global core.longpaths true`.

---

## English

The **entire DataCore** and **every language's `global.ini`** for each Star Citizen build
(LIVE and PTU), extracted from `Data.p4k` as readable JSON. One folder per channel, one
subfolder per build (`<version>-<channel>.<changelist>`), original paths preserved so the
relative record references resolve. Output is deterministic, so `git diff` between two
builds shows only what changed in the game. Each channel folder has an `ATUAL` file
naming the build currently in use. Use the sparse checkout above to fetch a single
build.
