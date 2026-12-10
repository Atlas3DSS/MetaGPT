# MetaGPT: The Multi-Agent Framework

## What We Cannot Say

- `certifies_zero_unknowns: false`.
- **Fork provenance and non-audit scope:** `Atlas3DSS/MetaGPT` is a GitHub fork of [`FoundationAgents/MetaGPT`](https://github.com/FoundationAgents/MetaGPT) (formerly `geekan/MetaGPT`), frozen at upstream commit `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0` (`2023-08-06T08:26:09Z`; `6,141` commits behind upstream `main` as of `2026-12-09`). All non-README code/assets match upstream commit `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0` (`0` non-README code commits ahead of `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0`); the sole Atlas3DSS addition is this README-only epistemic header. Upstream source code, prompts, assets, and documentation are not Atlas3DSS original work.
- **No Atlas execution, test, or security verification:** Atlas3DSS has not installed `requirements.txt`, built `Dockerfile`, pulled or audited `metagpt/metagpt:v0.3.1` (whose upstream Docker command passes `--privileged`), executed `startup.py`, or run `pytest` over `tests/metagpt/`. No `.github/` CI workflow or Atlas3DSS test log exists in this fork.
- **Unverified upstream capability, cost, and quality claims:** We cannot verify that current LLM endpoints reproduce the static GPT-4 example (`docs/resources/workspace/content_rec_sys/resources/data_api_design.png`), stay near the August 2023 cost estimates (`$0.2` for analysis/design, `$2.0` for a full project), or yield better code quality with `--code_review True`. Safety, correctness, and executability of LLM-generated repositories are unverified.
- **Stale runtime, dependency, and API surface:** `requirements.txt` pins August 2023 packages (`openai==0.27.8`, `langchain==0.0.231`, `pydantic==1.10.7`, `anthropic==0.3.6`, `tiktoken==0.3.3`, `PyYAML==6.0`, `numpy==1.24.3`, `pandas==1.4.1`, `pytest==7.2.2`, `setuptools==65.6.3`), `Dockerfile` uses `nikolaik/python-nodejs:python3.9-nodejs20-slim`, and `config/config.yaml` defaults to `OPENAI_API_MODEL: "gpt-4"` with `UPDATE_COSTS: false` and `CALC_USAGE: false`. Compatibility with current Python toolchains, Chromium/Mermaid CLI (`@mermaid-js/mermaid-cli`), and current OpenAI/Anthropic APIs is unknown.
- **External links and upstream support commitments:** External badges, Discord/Twitter/WeChat links, Docker Hub tags, legacy `geekan/metagpt` URLs, and upstream contact commitments (`alexanderwu@fuzhi.ai`, `2-3 business days`) belong to upstream and are neither maintained nor verified by Atlas3DSS.

## What We Can Falsify

| Falsifiable Statement | Binary Kill Condition | Status | Observed Basis |
| --- | --- | --- | --- |
| All non-README code/assets in `Atlas3DSS/MetaGPT` match upstream `FoundationAgents/MetaGPT` commit `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0` (`0` non-README code commits ahead of `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0`); the sole Atlas3DSS addition is this README-only epistemic header. | `git diff --name-only a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0 HEAD -- ':(exclude)README.md'` outputs any path. | not yet falsified | Pre-header GitHub compare against upstream `main` confirmed merge-base `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0` and single branch `main`. |
| All 9 relative paths linked in the upstream README (`docs/resources/MetaGPT-logo.jpeg`, `docs/README_CN.md`, `docs/README_JA.md`, `docs/ROADMAP.md`, `docs/resources/MetaGPT-WeChat-Personal.jpeg`, `docs/resources/software_company_cd.jpeg`, `docs/resources/workspace/content_rec_sys/resources/data_api_design.png`, `config/config.yaml`, `config/puppeteer-config.json`) exist at `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0`. | Any of those 9 paths is absent from the repository tree. | not yet falsified | All 9 paths returned `file` via GitHub Contents API on `2026-12-09`. |
| Package license metadata in `setup.py` matches `LICENSE` (`Copyright (c) Chenglin Wu`, MIT) and the README MIT badge. | `setup.py` declares a license other than MIT while `LICENSE` is MIT. | falsified | `setup.py` sets `license="Apache 2.0"`, conflicting with `LICENSE` (MIT) and the README badge. |
| The upstream README `Usage` block and `mmdc` note accurately match `startup.py` flags and `metagpt/config.py` config filenames. | `startup.py` exposes flags absent from the README `Usage` block, or `metagpt/config.py` loads a filename other than `config.yml`. | falsified | `startup.py` adds `--code_review` and `--run_tests` (hiring `QaEngineer()`) plus `Engineer(n_borg=5, use_code_review=code_review)`, absent from the `Usage` block; `metagpt/config.py` loads `config/config.yaml` and `config/key.yaml`, not `config.yml`. |
| Installing `requirements.txt` or building `Dockerfile` succeeds and `pytest tests/metagpt` passes on a clean target environment. | `pip install -r requirements.txt`, `docker build .`, or `pytest tests/metagpt` exits non-zero. | untested | No Atlas3DSS install, Docker build, or `pytest` run exists for this fork. |
| Running `python startup.py` reproduces the documented GPT-4 artifacts within `$0.2` (analysis/design) and `$2.0` (full project) API spend, and `--code_review True` measurably improves generated code quality. | Execution fails against current APIs, measured spend exceeds `$0.2` / `$2.0`, or controlled evaluation shows no quality gain from `--code_review True`. | untested | No Atlas3DSS LLM run, cost log, or code-quality evaluation exists; `config/config.yaml` sets `UPDATE_COSTS: false` and `CALC_USAGE: false`. |

## What We Cannot Falsify

These items are human scope, design, and governance commitments carrying zero weight inside formal or empirical verdicts:

- **Multi-agent SOP framing:** Upstream's choice to organize LLM agents into software-company roles (`ProductManager`, `Architect`, `ProjectManager`, `Engineer`, `QaEngineer`) around `Code = SOP(Team)` is an architectural commitment, not a falsifiable empirical law.
- **Snapshot retention policy:** Retaining `Atlas3DSS/MetaGPT` as a frozen August 2023 fork at `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0` rather than syncing `6,141+` upstream commits or archiving the repository is an Atlas3DSS stewardship choice.
- **Verbatim upstream preservation:** Keeping upstream attribution, `LICENSE`, and upstream README prose verbatim below this header (rather than editing upstream documentation or patching upstream's `LICENSE` vs `setup.py` metadata mismatch in code) is a documentation-integrity choice.
- **Licensing choice:** Upstream's selection of the MIT License (`LICENSE`, `Copyright (c) Chenglin Wu`)—and any legal reconciliation with `setup.py`'s `Apache 2.0` string—is a legal/normative commitment outside empirical falsification.

---

*Upstream `FoundationAgents/MetaGPT` (formerly `geekan/MetaGPT`) README preserved verbatim below (commit `a5cb2fdd48359b04ef4183a0fdd825fd4cf5cad0`, 2023-08-06).*

<p align="center">
<a href=""><img src="docs/resources/MetaGPT-logo.jpeg" alt="MetaGPT logo: Enable GPT to work in software company, collaborating to tackle more complex tasks." width="150px"></a>
</p>

<p align="center">
<b>Assign different roles to GPTs to form a collaborative software entity for complex tasks.</b>
</p>

<p align="center">
<a href="docs/README_CN.md"><img src="https://img.shields.io/badge/文档-中文版-blue.svg" alt="CN doc"></a>
<a href="README.md"><img src="https://img.shields.io/badge/document-English-blue.svg" alt="EN doc"></a>
<a href="docs/README_JA.md"><img src="https://img.shields.io/badge/ドキュメント-日本語-blue.svg" alt="JA doc"></a>
<a href="https://discord.gg/wCp6Q3fsAk"><img src="https://dcbadge.vercel.app/api/server/wCp6Q3fsAk?compact=true&style=flat" alt="Discord Follow"></a>
<a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
<a href="docs/ROADMAP.md"><img src="https://img.shields.io/badge/ROADMAP-路线图-blue" alt="roadmap"></a>
<a href="docs/resources/MetaGPT-WeChat-Personal.jpeg"><img src="https://img.shields.io/badge/WeChat-微信-blue" alt="roadmap"></a>
<a href="https://twitter.com/DeepWisdom2019"><img src="https://img.shields.io/twitter/follow/MetaGPT?style=social" alt="Twitter Follow"></a>
</p>

1. MetaGPT takes a **one line requirement** as input and outputs **user stories / competitive analysis / requirements / data structures / APIs / documents, etc.**
2. Internally, MetaGPT includes **product managers / architects / project managers / engineers.** It provides the entire process of a **software company along with carefully orchestrated SOPs.**
   1. `Code = SOP(Team)` is the core philosophy. We materialize SOP and apply it to teams composed of LLMs.

![A software company consists of LLM-based roles](docs/resources/software_company_cd.jpeg)

<p align="center">Software Company Multi-Role Schematic (Gradually Implementing)</p>

## Examples (fully generated by GPT-4)

For example, if you type `python startup.py "Design a RecSys like Toutiao"`, you would get many outputs, one of them is data & api design

![Jinri Toutiao Recsys Data & API Design](docs/resources/workspace/content_rec_sys/resources/data_api_design.png)

It requires around **$0.2** (GPT-4 api's costs) to generate one example with analysis and design, around **$2.0** to a full project.

## Installation

### Traditional Installation

```bash
# Step 1: Ensure that NPM is installed on your system. Then install mermaid-js.
npm --version
sudo npm install -g @mermaid-js/mermaid-cli

# Step 2: Ensure that Python 3.9+ is installed on your system. You can check this by using:
python --version

# Step 3: Clone the repository to your local machine, and install it.
git clone https://github.com/geekan/metagpt
cd metagpt
python setup.py install
```

**Note:**

- If already have Chrome, Chromium, or MS Edge installed, you can skip downloading Chromium by setting the environment variable
`PUPPETEER_SKIP_CHROMIUM_DOWNLOAD` to `true`.

- Some people are [having issues](https://github.com/mermaidjs/mermaid.cli/issues/15) installing this tool globally. Installing it locally is an alternative solution,

    ```bash
    npm install @mermaid-js/mermaid-cli
    ```

- don't forget to the configuration for mmdc in config.yml

    ```yml
    PUPPETEER_CONFIG: "./config/puppeteer-config.json"
    MMDC: "./node_modules/.bin/mmdc"
    ```

### Installation by Docker

```bash
# Step 1: Download metagpt official image and prepare config.yaml
docker pull metagpt/metagpt:v0.3.1
mkdir -p /opt/metagpt/{config,workspace}
docker run --rm metagpt/metagpt:v0.3.1 cat /app/metagpt/config/config.yaml > /opt/metagpt/config/key.yaml
vim /opt/metagpt/config/key.yaml # Change the config

# Step 2: Run metagpt demo with container
docker run --rm \
    --privileged \
    -v /opt/metagpt/config/key.yaml:/app/metagpt/config/key.yaml \
    -v /opt/metagpt/workspace:/app/metagpt/workspace \
    metagpt/metagpt:v0.3.1 \
    python startup.py "Write a cli snake game"

# You can also start a container and execute commands in it
docker run --name metagpt -d \
    --privileged \
    -v /opt/metagpt/config/key.yaml:/app/metagpt/config/key.yaml \
    -v /opt/metagpt/workspace:/app/metagpt/workspace \
    metagpt/metagpt:v0.3.1

docker exec -it metagpt /bin/bash
$ python startup.py "Write a cli snake game"
```

The command `docker run ...` do the following things:

- Run in privileged mode to have permission to run the browser
- Map host directory `/opt/metagpt/config` to container directory `/app/metagpt/config`
- Map host directory `/opt/metagpt/workspace` to container directory `/app/metagpt/workspace`
- Execute the demo command `python startup.py "Write a cli snake game"`

### Build image by yourself

```bash
# You can also build metagpt image by yourself.
git clone https://github.com/geekan/MetaGPT.git
cd MetaGPT && docker build -t metagpt:custom .
```

## Configuration

- Configure your `OPENAI_API_KEY` in any of `config/key.yaml / config/config.yaml / env`
- Priority order: `config/key.yaml > config/config.yaml > env`

```bash
# Copy the configuration file and make the necessary modifications.
cp config/config.yaml config/key.yaml
```

| Variable Name                              | config/key.yaml                           | env                                             |
| ------------------------------------------ | ----------------------------------------- | ----------------------------------------------- |
| OPENAI_API_KEY # Replace with your own key | OPENAI_API_KEY: "sk-..."                  | export OPENAI_API_KEY="sk-..."                  |
| OPENAI_API_BASE # Optional                 | OPENAI_API_BASE: "https://<YOUR_SITE>/v1" | export OPENAI_API_BASE="https://<YOUR_SITE>/v1" |

## Tutorial: Initiating a startup

```shell
python startup.py "Write a cli snake game"
# Use code review will cost more money, but will opt for better code quality.
python startup.py "Write a cli snake game" --code_review True 
```

After running the script, you can find your new project in the `workspace/` directory.
### Preference of Platform or Tool 

You can tell which platform or tool you want to use when stating your requirements.
```shell
python startup.py "Write a cli snake game based on pygame"
```
### Usage

```
NAME
    startup.py - We are a software startup comprised of AI. By investing in us, you are empowering a future filled with limitless possibilities.

SYNOPSIS
    startup.py IDEA <flags>

DESCRIPTION
    We are a software startup comprised of AI. By investing in us, you are empowering a future filled with limitless possibilities.

POSITIONAL ARGUMENTS
    IDEA
        Type: str
        Your innovative idea, such as "Creating a snake game."

FLAGS
    --investment=INVESTMENT
        Type: float
        Default: 3.0
        As an investor, you have the opportunity to contribute a certain dollar amount to this AI company.
    --n_round=N_ROUND
        Type: int
        Default: 5

NOTES
    You can also use flags syntax for POSITIONAL ARGUMENTS
```

### Code walkthrough

```python
from metagpt.software_company import SoftwareCompany
from metagpt.roles import ProjectManager, ProductManager, Architect, Engineer

async def startup(idea: str, investment: float = 3.0, n_round: int = 5):
    """Run a startup. Be a boss."""
    company = SoftwareCompany()
    company.hire([ProductManager(), Architect(), ProjectManager(), Engineer()])
    company.invest(investment)
    company.start_project(idea)
    await company.run(n_round=n_round)
```

You can check `examples` for more details on single role (with knowledge base) and LLM only examples.

## Contact Information

If you have any questions or feedback about this project, please feel free to contact us. We highly appreciate your suggestions!

- **Email:** alexanderwu@fuzhi.ai
- **GitHub Issues:** For more technical inquiries, you can also create a new issue in our [GitHub repository](https://github.com/geekan/metagpt/issues).

We will respond to all questions within 2-3 business days.

## Demo

https://github.com/geekan/MetaGPT/assets/2707039/5e8c1062-8c35-440f-bb20-2b0320f8d27d
