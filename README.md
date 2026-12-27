<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.svg"><img src="assets/mark-light.svg" width="110" alt="A deer rising out of a database cylinder"></picture>

# Deer AI models

**Ask in plain words, get SQL. On your own computer.**<br>
The small local models behind the assistant of Deer Client.

<a href="LICENSE"><img src="assets/badge-license.svg" alt="License: Apache 2.0"></a>
<img src="assets/badge-format.svg" alt="Format: GGUF Q4_K_M">
<img src="assets/badge-size.svg" alt="Size: 3.4 GB">
<img src="assets/badge-status.svg" alt="Status: MVP">

[What it does](#what-it-does) · [Results](#results) · [Try it](#try-it) · [Limits](#know-its-limits) · [Files](#files)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/demo-dark.svg"><img src="assets/demo-light.svg" width="100%" alt="On the left the tables customers and orders. On the right the request Top 5 customers by total amount of paid orders, and the query the model answered: it joins the two tables, keeps the paid orders, sums them and returns the first five"></picture>

<sub>A real answer of the model, as it wrote it.</sub>

</div>

**deer-ai-sql-1** is a 3.4 GB model that writes, fixes and explains SQL. It runs offline with [llama.cpp](https://github.com/ggml-org/llama.cpp), without an account or an API key: your requests and your schema stay on your computer.

It starts from Google's [Gemma 4 E2B-it](https://huggingface.co/google/gemma-4-E2B-it), adapted to the work people do in a database client.

> [!IMPORTANT]
> **This is an MVP, and it makes mistakes.** A query can run without errors and still answer a different question. Read every statement before you run it, and try it on test data first.

## What it does

- **Writes a query** from a request in English or Italian, using the tables you give it.
- **Fixes a statement** from the error the database returned.
- **Explains** what a statement does.
- **Says when it cannot be done**, instead of inventing a column.

It knows PostgreSQL, SQLite, MySQL and MariaDB. SQL Server and Oracle were not part of its training.

### It fixes what the database refused

```diff
  SELECT c.name, SUM(o.amount) AS total
  FROM customers c
- JOIN orders o ON o.client_id = c.id
+ JOIN orders o ON o.customer_id = c.id
  GROUP BY c.name
```

> There is no column client_id: it is called customer_id.

### It tells you when the data is not there

Asked for *the email address of every customer from London*, on a table without emails:

> The customers table has no column for the email address: this request cannot be answered with this schema.

## Results

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/results-dark.svg"><img src="assets/results-light.svg" width="100%" alt="Bar chart with four measures, before and after the training. The numbers are in the table below"></picture>

<details>
<summary><b>The same numbers as a table</b></summary>

| Measure | Gemma 4 E2B-it | deer-ai-sql-1 |
| --- | ---: | ---: |
| Same result as the expected answer | 32.4% | **93.0%** |
| Same result, in the same order | 24.2% | **91.9%** |
| The query runs without errors | 83.1% | **97.2%** |
| Impossible request recognised | 0% | **100%** |

</details>

We used 472 examples about subjects the model had not seen in training. The queries ran on the real database engines, and we compared their rows with the expected ones.

**Expect lower numbers in real use.** The test examples were built the same way as the training ones, on different tables. Requests written freely by people are harder.

## Try it

### In Deer Client

Open **Preferences › AI assistant**, choose **Deer AI SQL** and press **Download model**. The app downloads the parts, checks them and joins them for you. It shows you each query, and never runs one by itself.

Deer Client is in early preview, and its repository is not public yet.

### With llama.cpp

You need [llama.cpp](https://github.com/ggml-org/llama.cpp/releases) and about 4.5 GB of free memory. On macOS or Linux:

```sh
base=https://github.com/DeerHQ/deer-ai-models/releases/download/deer-ai-sql-1
curl -L -O "$base/deer-ai-sql-1.gguf.part1" -O "$base/deer-ai-sql-1.gguf.part2"
cat deer-ai-sql-1.gguf.part1 deer-ai-sql-1.gguf.part2 > deer-ai-sql-1.gguf
shasum -a 256 deer-ai-sql-1.gguf
```

The last line must print `7d9e93bb07f677a36e50580d0ed66e26286dc06b13a5763548d83cb03991b89c`. Then start the server:

```sh
llama-server -m deer-ai-sql-1.gguf --jinja --port 8080
```

It answers on `http://127.0.0.1:8080/v1`, with the same API as OpenAI, so any compatible client can use it.

<details>
<summary><b>A first request, with the prompt the model was trained on</b></summary>

The model works best with these instructions. Change the dialect, the tables and the request.

```sh
curl -s http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' -d @- <<'JSON'
{
  "temperature": 0,
  "messages": [
    {"role": "system", "content": "You write SQL for the SQLite dialect. Use only the tables and columns described in the schema the user gives you; if the request needs something that is not there, say so in an SQL comment. Reply with exactly one SQL statement inside a ```sql code block and nothing else. Comments inside the SQL are in English. The statement is not executed automatically: the user reviews it first."},
    {"role": "user", "content": "SQL dialect: SQLite\nSchema:\n\nTABLE customers (\n  id INTEGER NOT NULL,\n  name TEXT NOT NULL,\n  city TEXT,\n  PRIMARY KEY (id)\n)\n\nRequest:\nHow many customers are there in each city?"}
  ]
}
JSON
```

</details>

## Know its limits

- **Tell it what the values mean.** With a plain `status TEXT` column, a request about *paid orders* got a query that ignored the word *paid*. With the note `'paid', 'cancelled' or 'pending'` above the column, the answer was right. In Deer Client you can add these notes to tables and columns.
- **It can be wrong with confidence.** It may skip a condition, or say that something is missing when it is there.
- **Explanations can be imprecise.** Use them to find your way, not as proof.
- **It is small and does one thing.** It is not a general chat model.

## Files

GitHub accepts files up to 2 GB, so the model comes in two parts, to be joined in order. They are in the [deer-ai-sql-1 release](https://github.com/DeerHQ/deer-ai-models/releases/tag/deer-ai-sql-1).

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| [`deer-ai-sql-1.gguf.part1`](https://github.com/DeerHQ/deer-ai-models/releases/download/deer-ai-sql-1/deer-ai-sql-1.gguf.part1) | 1,713,330,320 | `4e40ef86b0dc8a3890e5f354e39a7f4eab74e06b33adbd6112c9bedef000cfd6` |
| [`deer-ai-sql-1.gguf.part2`](https://github.com/DeerHQ/deer-ai-models/releases/download/deer-ai-sql-1/deer-ai-sql-1.gguf.part2) | 1,713,330,320 | `41de0cb3290e2e6716ce7bb33c84971f4c8d740bc1ceb8f4f4eb1194a7a602c0` |
| Joined: `deer-ai-sql-1.gguf` | 3,426,660,640 | `7d9e93bb07f677a36e50580d0ed66e26286dc06b13a5763548d83cb03991b89c` |

<details>
<summary><b>How it was made</b></summary>

| | |
| --- | --- |
| Starting model | [Gemma 4 E2B-it](https://huggingface.co/google/gemma-4-E2B-it) by Google, Apache 2.0 |
| Training | LoRA with Unsloth, on examples built for Deer Client, then merged into the weights |
| Format | GGUF, quantised to Q4_K_M |

This repository holds the weights only, in its releases. There is no code here.

</details>

## Disclaimer

The model is provided "as is", without warranties of any kind. To the extent permitted by applicable law, its authors and contributors are not liable for any damage arising from its use, including lost or corrupted data. The full terms are in sections 7 and 8 of the [license](LICENSE).

## License

[Apache License 2.0](LICENSE), like the model it starts from. See [NOTICE](NOTICE) for the attributions.
