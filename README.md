# \# Local LLM Legal Assistant

# 

# An open-weight LLM running on infrastructure I control, answering questions

# about animal cruelty law with references to specific articles.

# Measured on three axes: quality, speed, cost.

# 

# \## Why a closed perimeter

# 

# \- Data stays inside: personal and legal data cannot be sent to an external API provider.

# \- Fixed model version: no silent provider updates, reproducible results.

# \- Cost: at high request volume, own hardware beats per-token pricing.

# 

# \## Done when

# 

# \- \[ ] Model runs with one command: Ollama on a laptop, vLLM on a GPU

# \- \[ ] Code talks to the model through an OpenAI-compatible API

# \- \[ ] Eval set of 20–30 questions with reference answers checked by a lawyer

# \- \[ ] Speed benchmark (TTFT, tokens/s, p95) and cost per 1,000 requests

# \- \[ ] RAG over the law text and a simple agent with two tools

# 

# \## Early findings

# 

# First run: `gemma3:4b` in Ollama, CPU only (i7-1255U, 16 GB RAM).

# 

# | Metric | English | Russian |

# | --- | --- | --- |

# | Tokens per word | 1.15 | 1.63 |

# | Generation speed | 7.5 tok/s | 7.7 tok/s |

# | Prefill speed | 42 tok/s | 45 tok/s |

# 

# \- Russian costs \~1.4x more tokens than English for the same meaning.

# \- Generation speed does not depend on language; token count does.

# \- CPU prefill (\~45 tok/s) means a 2,000-token RAG prompt waits \~40 s

# &#x20; for the first token, so RAG needs a GPU.

# 

# \## Progress

# 

# | Date | Step |

# | --- | --- |

# | 2026-12-02 | Ollama + gemma3:4b running locally, first token measurements |

