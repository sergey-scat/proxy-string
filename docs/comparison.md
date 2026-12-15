# Library Comparison & Benchmarks

This page compares **`proxy-string`** (`1.1.0`) against four alternative PyPI proxy parsing and serialization libraries through **live code execution**, functional correctness tests, and high-volume benchmarks rather than documentation review alone.

## Candidates Evaluated

| Package | Version | License | Runtime Dependencies |
| :--- | :---: | :---: | :--- |
| **`proxy-string`** | `1.1.0` | MIT | `aiofiles`, `attrs`, `pywhatwgurl` (`can-ada` / `ada-url` optional) |
| **`proxy-converter`** | `0.1.0` | MIT | None (`aiohttp-socks` / `python-socks` optional) |
| **`better-proxy`** | `1.3.1` | None specified | `pydantic >=2` (5 transitive packages) |
| **`proxystr`** | `2.1.3` | MIT | `httpx >=0.27,<0.28`, `httpx-socks >=0.9,<0.10`, `pydantic >=2.0,<3.0` (15 transitive packages) |
| **`proxyutils`** | `0.1.0` | MIT | None |

---

## Methodology & Evaluation Matrix

All candidates were evaluated on **Python 3.12.10** (`Windows 11 AMD64`, evaluated **2026-12-15**) using a two-stage decision matrix backed by automated test suites and microbenchmarks.

### Stage 1: Stop-Criteria (Pass / Fail Gates)

A library must pass every mandatory gate before qualifying as a baseline dependency:

1. **I/O-Free Parsing**: Object construction, parsing, and serialization must perform zero DNS lookups, socket creation, or blocking network calls (verified by monkeypatching `socket.socket`, `socket.getaddrinfo`, `socket.gethostbyname`, `socket.gethostbyaddr`, and `socket.create_connection`).
2. **Base Protocols**: Correct handling of `http`, `https`, `socks4`, `socks4a`, `socks5`, and `socks5h` without silently dropping the remote-DNS flag.
3. **Safe URL Round-Trip**: Serializing credentials with special characters (`@`, `:`, `#`, `/`, `%`) to a URL and feeding that URL into real HTTP clients (verified with `httpx.Proxy` and re-parsing) must preserve exact fields without corruption or syntax errors.
4. **Compatibility & License**: Support for Python 3.12+, absence of restrictive/conflicting version pins, and a permissive open-source license (`MIT` / `BSD` / `Apache-2.0`).

### Stage 2: Weighted Evaluation Matrix

Each candidate is scored from **0** to **5** on six weighted criteria (`total = sum(score_i * weight_i / 100)`):

| # | Criterion | Weight | What Is Verified |
| :-: | :--- | :---: | :--- |
| 1 | **Format Parsing & Edge Cases** | **25%** | URLs, colon/at/pipe-delimited text formats (`ip:port:user:pass`, `user:pass@ip:port`, `user:pass\|ip:port`, `host\|port\|user\|pass`), IPv6 (`[::1]:8080`), IDN/Punycode, `socks4a`/`socks5h`, raw and percent-encoded special characters (`@`, `:`, `#`, `%`, `/`), whitespace trimming, dicts, JSON, and files |
| 2 | **Serialization & Client Exports** | **20%** | Ready-to-use exports for `httpx`, `aiohttp`, `requests`, `curl_cffi`, `Playwright` (`server`/`username`/`password`), custom output templates, and compliant RFC 3986 percent-encoding |
| 3 | **Validation, Typing & Safety** | **20%** | Port range (`1–65535`), host, and scheme validation at initialization; typed exceptions; complete type hints + PEP 561 `py.typed`; password masking in `repr()`/`str()`; immutability and hashability (`set`/`dict`) |
| 4 | **Performance & Memory** | **15%** | Cold parsing & serialization throughput on **50,000+ unique proxies**, warm-cache throughput, file batch loading, memory footprint (`__slots__` / `tracemalloc` RAM per 50,000 objects) |
| 5 | **API Ergonomics & Dependencies** | **10%** | Pythonic interface (`from_string`, `from_file`, immutable `with_*` copy helpers), Pydantic v2 interoperability without a hard runtime dependency, minimal dependency footprint |
| 6 | **Maturity, Tests & Maintenance** | **10%** | Edge-case test coverage, documentation quality, SemVer API stability, and active maintenance |

??? info "Scoring Scale (0–5) & Interpretation Thresholds"
    - **0**: Missing or critical bugs (e.g. silently corrupts a password containing `@` or accepts port `99999`).
    - **1**: Works only for clean `http://ip:port` URLs; requires manual pre-cleaning and reassembly.
    - **2**: Covers basic formats, but fails complex cases (IPv6, `socks5h`, special characters) or pulls heavy transitive dependencies (`httpx`, `pydantic`).
    - **3**: Reliable basic parser/converter, but lacks some export formats, strict validation, secret masking, or `py.typed`.
    - **4**: Strong implementation: handles most edge cases, exports cleanly for major clients, well-typed, predictable memory usage.
    - **5**: Reference implementation: minimal/zero dependencies, `__slots__`, strict validation, safe `repr`, comprehensive edge-case coverage, and full client exports.

    **Total Score Interpretation:**

    - **4.3 – 5.0**: Production-ready standard; can be adopted directly without wrapper layers.
    - **3.5 – 4.2**: Workable choice with clear trade-offs (e.g. add thin export or masking helpers).
    - **Below 3.5**: Safer to write a custom frozen `@dataclass(slots=True)` over `urllib.parse` and `ipaddress`.

### Automated Verification Harness

1. **42 Functional Cases (Groups A–F)** + **Group G Throughput Benchmarks** (`300` timed iterations / `30` warmup per functional case; `1,000`-item batch pools; `5,000`-line file batch). For `proxy-string`, internal `@lru_cache` is bypassed (`__wrapped__` + `clear_cache()`) in all cold tests (`A–F`, `G1a`, `G1b`, `G3`) and enabled only in `G2` (Warm Pool).
2. **50,000-Proxy Cold Batch & `tracemalloc` Audit**: Separate clean timing pass (with `gc` disabled and without `tracemalloc` instrumentation overhead) plus a dedicated `tracemalloc` pass measuring live and peak RAM across 50,000 retained instances.
3. **Round-Trip & Interop Probes**: Live verification against `httpx.Proxy(...)`, Pydantic v2 `BaseModel` / `TypeAdapter` validation & JSON serialization, and `socket`/DNS monkeypatching.

---

## Results

### Stage 1: Stop-Criteria Gate Results

Only **`proxy-string`** passes all four Stage 1 stop-criteria. For full transparency, the eliminated candidates are also scored in Stage 2 below.

| Stop-Criterion | `proxy-string` (`1.1.0`) | `proxy-converter` (`0.1.0`) | `better-proxy` (`1.3.1`) | `proxystr` (`2.1.3`) | `proxyutils` (`0.1.0`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **I/O-Free Parsing** | **PASS** | **PASS** | **PASS** | **PASS** | **PASS** |
| **Base Protocols** (`http`, `https`, `socks4/4a`, `socks5/5h`) | **PASS** | **PASS** | **FAIL** (`ValidationError` on `socks4a`/`socks5h`) | **FAIL** (`ValidationError` on `socks4a`/`socks5h`) | **PASS** |
| **Safe URL Round-Trip** | **PASS** | **FAIL** (no percent-encoding; `#`/`/` break `httpx.Proxy`, `%20` decodes to space) | **FAIL** (breaks on `@`, `#`, `/`, `%20`, `user@host`) | **FAIL** (breaks on `@`, `:`, `#`, `/`, `%20`, `user@host`) | **FAIL** (silently truncates password on `@`/`:`) |
| **Compatibility & License** | **PASS** | **PASS** | **FAIL** (no license in PyPI/GitHub) | **FAIL** (`httpx <0.28` upper pin) | **PASS** |
| **Stage 1 Result** | **PASS** | **FAIL** | **FAIL** | **FAIL** | **FAIL** |

### Stage 2: Weighted Matrix Scores

| # | Criterion | Weight | `proxy-string` (`1.1.0`) | `proxy-converter` (`0.1.0`) | `better-proxy` (`1.3.1`) | `proxystr` (`2.1.3`) | `proxyutils` (`0.1.0`) |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **Format Parsing & Edge Cases** | **25%** | **5** (`1.25`) | **3** (`0.75`) | **2** (`0.50`) | **2** (`0.50`) | **0** (`0.00`) |
| 2 | **Serialization & Client Exports** | **20%** | **4** (`0.80`) | **3** (`0.60`) | **2** (`0.40`) | **2** (`0.40`) | **1** (`0.20`) |
| 3 | **Validation, Typing & Safety** | **20%** | **4** (`0.80`) | **3** (`0.60`) | **1** (`0.20`) | **2** (`0.40`) | **0** (`0.00`) |
| 4 | **Performance & Memory** | **15%** | **4** (`0.60`) | **5** (`0.75`) | **2** (`0.30`) | **2** (`0.30`) | **3** (`0.45`) |
| 5 | **API Ergonomics & Dependencies** | **10%** | **4** (`0.40`) | **4** (`0.40`) | **3** (`0.30`) | **1** (`0.10`) | **2** (`0.20`) |
| 6 | **Maturity, Tests & Maintenance** | **10%** | **5** (`0.50`) | **3** (`0.30`) | **2** (`0.20`) | **2** (`0.20`) | **2** (`0.20`) |
| — | **Total Weighted Score** | **100%** | **4.35** | **3.40** | **1.90** | **1.90** | **1.05** |

### Functional Test Suite (42 Cases: Groups A–F)

Results format per cell: **PASS / DIFF / FAIL / UNSUPPORTED** (median latency in microseconds).

| Category (Cases) | `proxy-string[can_ada]` | `proxy-string[ada_url]` | `proxy-string[pywhatwgurl]` | `proxy-converter` | `proxyutils` | `proxystr` | `better-proxy` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A. URL & Protocols** (11) | **11**/0/0/0 (`6.6 us`) | **11**/0/0/0 (`7.7 us`) | **11**/0/0/0 (`30.7 us`) | **7**/3/1/0 (`1.6 us`) | **6**/4/1/0 (`6.3 us`) | **4**/3/4/0 (`10.6 us`) | **4**/3/4/0 (`5.0 us`) |
| **B. Text Formats** (11) | **10**/1/0/0 (`11.1 us`) | **10**/1/0/0 (`14.2 us`) | **10**/1/0/0 (`46.5 us`) | **7**/2/1/1 (`2.3 us`) | **7**/2/1/1 (`9.1 us`) | **8**/0/2/1 (`10.2 us`) | **5**/1/3/2 (`5.0 us`) |
| **C. Validation & Constraints** (7) | **7**/0/0/0 (`4.8 us`) | **7**/0/0/0 (`4.5 us`) | **7**/0/0/0 (`4.5 us`) | **4**/0/1/2 (`1.3 us`) | **4**/0/1/2 (`4.9 us`) | **5**/0/0/2 (`2.4 us`) | **4**/0/1/2 (`5.7 us`) |
| **D. Input Sources** (3) | **3**/0/0/0 (`130.8 us`) | **3**/0/0/0 (`142.1 us`) | **3**/0/0/0 (`300.3 us`) | **0**/0/0/3 (`-`) | **0**/0/0/3 (`-`) | **0**/0/1/2 (`-`) | **0**/0/1/2 (`-`) |
| **E. Serialization & Clients** (6) | **6**/0/0/0 (`1.5 us`) | **6**/0/0/0 (`1.2 us`) | **6**/0/0/0 (`1.3 us`) | **0**/3/0/3 (`0.4 us`) | **1**/2/0/3 (`0.1 us`) | **1**/3/0/2 (`5.1 us`) | **1**/3/0/2 (`0.4 us`) |
| **F. Model & Safety** (4) | **4**/0/0/0 (`24.7 us`) | **4**/0/0/0 (`33.1 us`) | **4**/0/0/0 (`96.4 us`) | **2**/1/0/1 (`4.8 us`) | **1**/1/2/0 (`8.9 us`) | **1**/0/1/2 (`66.2 us`) | **1**/0/2/1 (`9.9 us`) |
| **TOTAL (42)** | **41**/1/0/0 (`8.4 us`) | **41**/1/0/0 (`9.6 us`) | **41**/1/0/0 (`36.1 us`) | **20**/9/3/10 (`1.6 us`) | **19**/9/5/9 (`6.3 us`) | **19**/6/8/9 (`9.9 us`) | **15**/7/11/9 (`5.0 us`) |

**Key Empirical Observations:**

- **`proxy-string` (`1.1.0`)**: Zero failures across all 42 cases. The single `DIFF` (`B11`) occurs because `proxy-string` parses `user:pass|192.168.1.1:8080` and all four pipe formats, while intentionally rejecting the non-standard `[rotation_url]` suffix from `better-proxy`/`proxystr`.
- **`proxy-converter` (`0.1.0`)**: Fails omitted/`:0` default ports (`A5`), `user@`/`user:@` (`A7`), percent-decoding (`A8`), IDN/Punycode (`A11`), `user:pass:host:port` (`B5`), `user:` empty password (`B8`), and `socks4`+IPv6 validation (`C5`). Accepts invalid IPv4 octets such as `999.999.999.999`. Lacks `Playwright`, `from_file`, `from_dict`, `to_json`, and URL-encoding.
- **`better-proxy` (`1.3.1`)** & **`proxystr` (`2.1.3`)**: Both fail `socks4a`/`socks5h`, IPv6 URLs/text, Unicode credentials, IDN domains, `user@` credentials, default ports, `#` comments in files, and leak passwords in `repr()`. `better-proxy` also fails whitespace trimming and accepts malformed `bad:proxy:str:extra:fields:123` (`http://fields:123`).
- **`proxyutils` (`0.1.0`)**: Accepts invalid ports (`99999`, `-1`, `0`) and `999.999.999.999`, fails IPv6 (`ValueError`), lacks `__eq__`/`__hash__` (`F2`), and silently truncates passwords containing `@` or `:` (e.g. `http://user:p@ss@1.2.3.4:8080` becomes `password='p'`).

### Throughput & Memory Benchmarks

#### 50,000 Unique Proxies (Cold Parse, URL Dump, and `tracemalloc` Footprint)

| Package / Backend | Parse 50k Time | Parse Throughput | Dump 50k Time | Dump Throughput | RAM (50k Objects) | Bytes / Object | Model & `__slots__` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `proxy-string[can_ada]` | `0.336 s` | `148.6k ops/s` | `0.052 s` | `970.7k ops/s` | `14.33 MB` | `300.5 B` | `@attrs.frozen` (`slots=True`) |
| `proxy-string[ada_url]` | `0.479 s` | `104.5k ops/s` | `0.050 s` | `998.8k ops/s` | `14.33 MB` | `300.5 B` | `@attrs.frozen` (`slots=True`) |
| `proxy-string[pywhatwgurl]` | `2.236 s` | `22.4k ops/s` | `0.049 s` | `1,027.8k ops/s` | `14.39 MB` | `301.8 B` | `@attrs.frozen` (`slots=True`) |
| `proxy-converter` | `0.149 s` | `334.6k ops/s` | `0.014 s` | `3,713.6k ops/s` | `12.80 MB` | `268.5 B` | `@dataclass(frozen=True, slots=True)` |
| `better-proxy` | `0.245 s` | `204.0k ops/s` | `0.015 s` | `3,426.6k ops/s` | `60.10 MB` | `1,260.5 B` | Pydantic `BaseModel` (`__dict__`) |
| `proxyutils` | `0.506 s` | `98.8k ops/s` | `0.002 s` | `23,249.3k ops/s` | `24.67 MB` | `517.3 B` | Plain class (`__dict__`, cached URL) |
| `proxystr` | `0.557 s` | `89.7k ops/s` | `0.260 s` | `192.3k ops/s` | `28.80 MB` | `604.1 B` | `str` subclass (`__dict__`) |

#### Batch Benchmarks (Group G)

| Benchmark | `proxy-string[can_ada]` | `proxy-string[ada_url]` | `proxy-string[pywhatwgurl]` | `proxy-converter` | `better-proxy` | `proxyutils` | `proxystr` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **G1a: Cold common batch** | `90.3k/s` (`11.07 us`) | `66.8k/s` (`14.98 us`) | `19.2k/s` (`52.16 us`) | `467.3k/s` (`2.14 us`) | `198.6k/s` (`5.04 us`) | `116.6k/s` (`8.57 us`) | `93.5k/s` (`10.69 us`) |
| **G1b: Cold extended (IPv6/IDN/socks5h)** | `51.0k/s` (`19.61 us`) | `46.0k/s` (`21.72 us`) | `13.5k/s` (`74.03 us`) | `DIFF 406.6k/s` | `DIFF 142.0k/s` | `DIFF 147.3k/s` | `DIFF 109.8k/s` |
| **G2: Warm pool (16 proxies, LRU)** | `193.6k/s` (`5.17 us`) | `166.5k/s` (`6.01 us`) | `145.1k/s` (`6.89 us`) | `501.3k/s` (`1.99 us`) | `169.2k/s` (`5.91 us`) | `144.8k/s` (`6.91 us`) | `77.5k/s` (`12.90 us`) |
| **G3: File batch (5,000 lines)** | `119.0k/s` (`8.40 us`) | `73.7k/s` (`13.56 us`) | `20.9k/s` (`47.89 us`) | `UNSUP` | `201.3k/s` (`4.97 us`) | `UNSUP` | `77.7k/s` (`12.88 us`) |
| **G4: Export (URL + requests + pw)** | `357.2k/s` (`2.91 us`) | `283.5k/s` (`3.56 us`) | `313.8k/s` (`3.21 us`) | `DIFF 1,658.1k/s` | `689.0k/s` (`1.46 us`) | `DIFF 11,904.8k/s` | `64.0k/s` (`15.61 us`) |

### Safety, Typing & Ecosystem Feature Matrix

| Feature | `proxy-string` (`1.1.0`) | `proxy-converter` (`0.1.0`) | `better-proxy` (`1.3.1`) | `proxystr` (`2.1.3`) | `proxyutils` (`0.1.0`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| PEP 561 `py.typed` | Yes | Yes | No | No | No |
| Immutable & Hashable | Yes (`@attrs.frozen`) | Yes (frozen dataclass) | Mutable `BaseModel` | Protected fields / `str` | No (`__eq__` broken) |
| Secret Masking (`repr()` / `str()`) | `repr`: Yes (`***`) / `str`: No | Both masked (`***`) | Neither (leaks in both) | Neither (leaks in both) | `repr`/`str` omit fields |
| Pydantic v2 `BaseModel` Support | Native hook (zero runtime dep) | Dataclass native (no `str` parse) | Hard `pydantic` dep | Hard `pydantic` dep | Needs `arbitrary_types_allowed` |
| Custom Output Templates | Yes (`to_string` + `__format__`) | No | No | Yes (`ProxyPattern`) | No |
| Test Coverage & CI | 330 tests, 100% cov, `ruff` + `ty` | Beta (`0.1.0`) | No `py.typed`, no license | Stale `httpx <0.28` pin | 7 `unittest` methods |

---

## Conclusions

- **Recommended Library:** **`proxy-string` (`1.1.0`)** — weighted score **4.35 / 5.0**, clearing the **4.3–5.0** production-standard bar and ranking first on correctness, protocol fidelity, safety, and client coverage.
- **Why It Wins:** It is the only evaluated package that passes all four Stage 1 stop-criteria, scores **41/1/0/0** (`0` failures) across the 42-case test suite, ships `py.typed`, supports custom templates and pipe-delimited formats, integrates natively with Pydantic v2 without pulling `pydantic` at runtime, and keeps 50,000 instances at **14.33 MB** (`slots=True`).
- **Practical Guidance & Trade-Offs:**
  - **High-Throughput Batch Parsing:** Install `proxy-string[can_ada]` when parsing tens of thousands of unique URLs (`148.6k ops/s` cold vs `22.4k ops/s` on pure-Python `pywhatwgurl`; warm-pool LRU caching reaches `145k–194k ops/s` on all backends).
  - **Logging Safety:** `repr(proxy)` masks credentials (`'***'`), whereas `str(proxy)` intentionally returns `proxy.to_url()`. Use `repr(proxy)` or `proxy.origin` in log messages.
  - **`aiohttp` Separate Auth Dict:** `prepare_for("aiohttp")` returns a full proxy URL string accepted directly by `aiohttp` (`proxy=...`). If a separate `aiohttp.BasicAuth` object is required, build it from `proxy.origin`, `proxy.username`, and `proxy.password`.
  - **Mobile Rotation Suffixes:** Proprietary `[rotation_url]` annotations (`better-proxy` / `proxystr`) are intentionally out of scope and rejected with `InvalidProxyStringError`.
