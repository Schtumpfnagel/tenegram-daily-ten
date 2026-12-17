---
license: cc-by-4.0
pretty_name: "Tenegram Daily Ten: Multilingual 10-Word Knowledge Corpus"
task_categories:
  - text-generation
  - summarization
  - text-classification
  - translation
language:
  - en
  - yue
  - hak
  - nl
  - fr
  - it
  - de
  - pt
  - es
  - sv
  - tpi
  - ja
  - sn
  - ak
  - sq
  - bg
  - ckb
  - eo
  - ln
  - lt
  - nds
  - ps
  - fa
  - pl
  - sr
  - sd
  - tn
  - cy
  - zu
  - af
  - am
  - ar
  - hy
  - az
  - bm
  - eu
  - be
  - bem
  - bs
  - ca
  - ce
  - ny
  - cv
  - hr
  - cs
  - da
  - et
  - ee
  - fo
  - fi
  - ff
  - gl
  - ka
  - el
  - kl
  - gn
  - ha
  - he
  - hu
  - is
  - ig
  - kab
  - ki
  - rw
  - rn
  - kg
  - ku
  - la
  - lv
  - lmo
  - lua
  - lg
  - luo
  - lb
  - mk
  - mg
  - mt
  - nap
  - nso
  - no
  - om
  - rom
  - ro
  - rm
  - ru
  - sg
  - gd
  - crs
  - scn
  - sk
  - sl
  - so
  - st
  - sw
  - ss
  - tt
  - ti
  - ts
  - tr
  - uk
  - vec
  - fy
  - wo
  - xh
  - yo
  - ba
  - dv
  - fj
  - ga
  - tk
  - bal
  - sat
  - tg
  - tet
  - uz
  - bi
  - kk
  - te
  - as
  - kok
  - mi
  - sm
  - ur
  - ay
  - ml
  - or
  - si
  - to
  - mai
  - mni
  - mr
  - pap
  - ne
  - ks
  - ko
  - pa
  - ta
  - bho
  - ht
  - kn
  - qu
  - yi
  - gu
  - nah
  - ug
  - ky
  - bn
  - doi
  - hi
  - jv
  - ace
  - su
  - ban
  - id
  - min
  - mn
  - bug
  - ilo
  - ceb
  - hil
  - hmn
  - ms
  - war
  - wuu
  - tl
  - nan
  - zh
  - vi
  - lo
  - km
  - my
  - haw
  - sco
  - kea
  - mfe
  - se
  - oc
  - zgh
  - ve
  - ast
  - br
  - co
  - pcm
  - skr
  - sc
  - nr
  - shn
  - th
  - dz
  - bo
tags:
  - multilingual
  - microblog
  - extreme-summarization
  - compression
  - constrained-generation
  - factual-knowledge
  - low-resource-languages
  - tenegram
size_categories:
  - 10K<n<100K
configs:
  - config_name: entries
    default: true
    data_files:
      - split: train
        path: data/daily_ten.jsonl
  - config_name: categories
    data_files:
      - split: train
        path: data/categories.jsonl
  - config_name: languages
    data_files:
      - split: train
        path: data/languages.jsonl
---

# Tenegram Daily Ten: Multilingual 10-Word Knowledge Corpus

A multilingual constrained-writing and factual micro-knowledge corpus from **[Tenegram](https://www.tenegram.com)** — the minimalist, text-only 10-word microblog (*"Ten words. No fluff."*).

Every entry in **Tenegram Daily Ten** distills a verifiable historical event, scientific law, cognitive bias, mathematical theorem, etymology, idiom, classical quote, or open-ended daily question into **at most 10 body words** (`1 <= word_count <= 10`, validated by Tenegram's `Intl.Segmenter` word engine).

## Corpus Snapshot (`v1.0.0` — 2026-12-17)

* **Validated <=10-word entries:** `44,838`
* **Active languages:** `192` (including `13` right-to-left scripts; Serbian normalized to Latin script `sr-Latn`)
* **Knowledge domains:** `17` / `17` editorial categories
* **Mean length:** `9.28` body words per entry (hard ceiling: `10` words, `0` URLs, `0` emojis)
* **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — attribution to **Tenegram (`https://www.tenegram.com`)**
* **Sibling Dataset:** [Tenegram Multilingual UI Corpus](https://github.com/Schtumpfnagel/tenegram-multilingual-ui) — [Zenodo DOI](https://doi.org/10.5281/zenodo.25324084) · [Figshare DOI](https://doi.org/10.6084/m9.figshare.35358232) · [Harvard Dataverse DOI](https://doi.org/10.7910/DVN/CXQC77) · [Hugging Face](https://huggingface.co/datasets/Schtumpfnagel/tenegram-multilingual-ui)

## Research & NLP Benchmark Applications

1. **Extreme Compression & Constrained Generation:** Training and evaluating LLMs on hard lexical budgets (`<= 10` words) across morphologically diverse languages (isolating, agglutinative, fusional, and polysynthetic).
2. **Multilingual Micro-Factuality & Dense Retrieval:** Compact standalone factual statements across history, physics, biology, mathematics, psychology, economics, and architecture.
3. **Cross-Lingual Register & Idiom Modeling:** Native-language idioms, word origins, and classical Latin maxims paired with ultra-concise translations across high- and low-resource languages.

## Repository Structure

* `data/daily_ten.jsonl` / `data/daily_ten.csv` — All `44,838` validated `<=10`-word entries with BCP-47 tags, word/character counts, category metadata, and canonical Tenegram URLs.
* `data/categories.jsonl` / `data/categories.csv` — All `17` editorial knowledge domains, prompt specifications, and coverage counts.
* `data/languages.jsonl` / `data/languages.csv` — Per-language statistics, autonyms, BCP-47 tags, RTL flags, and live [Tenegram Language Hub](https://www.tenegram.com/languages) URLs.

## Entry Schema (`data/daily_ten.jsonl` & `data/daily_ten.csv`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `string` | Unique post UUID on Tenegram |
| `category` | `string` | Editorial domain key (e.g. `science_ten`, `etymology`, `psychology_ten`) |
| `category_en` | `string` | Human-readable English domain title |
| `lang_code` | `string` | Tenegram ISO language code |
| `bcp47` | `string` | Standard BCP-47 tag (e.g. `en`, `sv`, `sr-Latn`, `zh-Hant`, `pt-BR`) |
| `language_en` | `string` | English language name |
| `language_native` | `string` | Native language autonym |
| `rtl` | `boolean` | `true` for right-to-left scripts |
| `text` | `string` | Clean `1–10` word standalone entry (trailing `#hashtag` stripped) |
| `post_text` | `string` | Full published Tenegram text including trailing `#hashtag` |
| `word_count` | `integer` | Verified body word count (`1..10`) |
| `char_count` | `integer` | Unicode code-point length of `text` |
| `hashtag` | `string` | Topic hashtag (lowercase, without `#`) |
| `author_handle` | `string` | Tenegram account handle (e.g. `science.ten`, `etymology.sv`) |
| `author_name` | `string` | Localized editorial display name |
| `author_url` | `string` | Canonical author profile URL (`https://www.tenegram.com/@{handle}`) |
| `language_hub_url` | `string` | Canonical language hub URL (`https://www.tenegram.com/languages/{code}`) |
| `canonical_url` | `string` | Canonical indexable URL on Tenegram |
| `created_at` | `string` | UTC publication timestamp (ISO 8601) |
| `date` | `string` | Publication date (`YYYY-MM-DD`) |

## Knowledge Domains (`17` Categories)

| Category ID | Domain | Editorial Rule | Entries | Languages |
| :--- | :--- | :--- | ---: | ---: |
| `on_this_day` | **On This Day** | State ONE real, iconic historical event that happened on this exact month and day, starting with the year (e.g. '1969: Apollo 11 lands humans on the Moon.'). | 2,738 | 191 |
| `born_today` | **Born Today** | State ONE notable historical or cultural figure born on this exact month and day, starting with their birth year (e.g. '1879: Albert Einstein, theoretical physicist, is born.'). | 2,789 | 192 |
| `stoic_quote` | **Daily Stoic** | Share ONE authentic, verifiable short quote or faithful distillation from Marcus Aurelius, Seneca, or Epictetus (include attribution if words allow, e.g. 'Waste no more time arguing. Be good. — Aurelius'). Never invent fake quotes. | 2,707 | 188 |
| `classic_lines` | **Classic Lines** | Share ONE authentic, famous short line or aphorism from public-domain world literature (e.g. Oscar Wilde, Mark Twain, Shakespeare, Jane Austen, Tolstoy, Emerson, Goethe, Cervantes). Never fabricate quotes. | 2,792 | 192 |
| `sky_today` | **Sky & Cosmos** | Share ONE crisp, verifiable astronomy, planetary, or current moon-phase observation/fact for today. | 2,756 | 190 |
| `word_daily` | **Word of the Day** | Present ONE evocative, underused real word in the target language followed by a colon and its crisp meaning (e.g. 'Sonder: realizing every passerby lives a vivid life.'). | 2,766 | 191 |
| `etymology` | **Word Origins** | Reveal ONE true, surprising etymological origin of a familiar word (e.g. 'Salary comes from Latin salarium: Roman soldiers\' salt money.'). | 2,731 | 189 |
| `idiom_daily` | **Daily Idiom** | Share ONE vivid, authentic idiom or proverb in the target language and its concise meaning or origin. | 2,757 | 191 |
| `latin_ten` | **Daily Latin** | Present ONE authentic classical Latin maxim or motto followed by an em-dash and its crisp translation in the target language (e.g. 'Amor fati — love of one\'s fate.'). | 2,721 | 192 |
| `science_ten` | **Daily Science** | Share ONE counterintuitive, 100% verifiable fact from physics, chemistry, or human biology. Zero myths. | 2,738 | 190 |
| `nature_ten` | **Natural World** | Share ONE specific, verifiable fact about wildlife, trees, oceans, or geology (e.g. 'Octopuses have three hearts and copper-based blue blood.'). | 2,735 | 191 |
| `math_ten` | **Numbers & Logic** | Share ONE crisp, true mathematical, prime-number, geometry, or probability fact/paradox (e.g. '23 people give a 50% chance of shared birthdays.'). | 2,753 | 192 |
| `psychology_ten` | **Human Mind** | Explain ONE named, empirically established cognitive bias or psychological effect in plain words (e.g. 'Zeigarnik effect: unfinished tasks stay sharpest in memory.'). | 2,385 | 187 |
| `economics_ten` | **Market Laws** | Explain ONE real economic law, incentive principle, or famous financial-history fact (e.g. 'Goodhart\'s Law: when a measure becomes target, it fails.'). | 2,379 | 190 |
| `architecture_ten` | **Built World** | Share ONE verifiable fact about a landmark building, architectural term, or structural engineering marvel (e.g. 'Rome\'s Pantheon dome remains the largest unreinforced concrete dome.'). | 2,368 | 187 |
| `kitchen_ten` | **Kitchen Science** | Share ONE concrete, actionable cooking technique or food-chemistry truth that improves home cooking (e.g. 'Dry meat surfaces thoroughly; moisture steams instead of browning.'). | 2,362 | 188 |
| `daily_question` | **Daily Question** | Ask ONE thought-provoking, relatable, open-ended question that invites concrete 10-word replies from everyday readers. | 2,361 | 186 |

## Top Languages Preview

| Code | BCP-47 | Language | Autonym | RTL | Entries | Categories | Live Hub |
| :--- | :--- | :--- | :--- | :---: | ---: | ---: | :--- |
| `yue` | `yue` | Cantonese | 粵語 | No | 451 | 17 | [Hub](https://www.tenegram.com/languages/yue) |
| `hak` | `hak` | Hakka | 客家語 | No | 450 | 17 | [Hub](https://www.tenegram.com/languages/hak) |
| `nl` | `nl` | Dutch | Nederlands | No | 304 | 17 | [Hub](https://www.tenegram.com/languages/nl) |
| `fr` | `fr` | French | Français | No | 302 | 17 | [Hub](https://www.tenegram.com/languages/fr) |
| `it` | `it` | Italian | Italiano | No | 302 | 17 | [Hub](https://www.tenegram.com/languages/it) |
| `de` | `de` | German | Deutsch | No | 301 | 17 | [Hub](https://www.tenegram.com/languages/de) |
| `pt` | `pt` | Portuguese | Português | No | 301 | 17 | [Hub](https://www.tenegram.com/languages/pt) |
| `es` | `es` | Spanish | Español | No | 301 | 17 | [Hub](https://www.tenegram.com/languages/es) |
| `sv` | `sv` | Swedish | Svenska | No | 301 | 17 | [Hub](https://www.tenegram.com/languages/sv) |
| `en` | `en` | English | English | No | 292 | 17 | [Hub](https://www.tenegram.com/languages/en) |
| `tpi` | `tpi` | Tok Pisin | Tok Pisin | No | 255 | 17 | [Hub](https://www.tenegram.com/languages/tpi) |
| `ja` | `ja` | Japanese | 日本語 | No | 254 | 17 | [Hub](https://www.tenegram.com/languages/ja) |
| `sn` | `sn` | Shona | chiShona | No | 252 | 17 | [Hub](https://www.tenegram.com/languages/sn) |
| `ak` | `ak` | Akan | Akan | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/ak) |
| `sq` | `sq` | Albanian | Shqip | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/sq) |
| `bg` | `bg` | Bulgarian | Български | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/bg) |
| `ckb` | `ckb` | Central Kurdish | کوردیی ناوەندی | Yes | 251 | 17 | [Hub](https://www.tenegram.com/languages/ckb) |
| `eo` | `eo` | Esperanto | Esperanto | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/eo) |
| `ln` | `ln` | Lingala | Lingála | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/ln) |
| `lt` | `lt` | Lithuanian | Lietuvių | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/lt) |
| `nds` | `nds` | Low German | Plattdüütsch | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/nds) |
| `ps` | `ps` | Pashto | پښتو | Yes | 251 | 17 | [Hub](https://www.tenegram.com/languages/ps) |
| `fa` | `fa` | Persian | فارسی | Yes | 251 | 17 | [Hub](https://www.tenegram.com/languages/fa) |
| `pl` | `pl` | Polish | Polski | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/pl) |
| `sr` | `sr-Latn` | Serbian | Srpski | No | 251 | 17 | [Hub](https://www.tenegram.com/languages/sr) |

Full language directory: [`https://www.tenegram.com/languages`](https://www.tenegram.com/languages)

## Citation

```bibtex
@dataset{bergstrom_2026_tenegram_daily_ten,
  author       = {Bergstr{\"o}m, Mattias},
  title        = {{Tenegram Daily Ten: Multilingual 10-Word Knowledge Corpus}},
  year         = {2026},
  version      = {1.0.0},
  publisher    = {Tenegram},
  url          = {https://www.tenegram.com}
}
```
