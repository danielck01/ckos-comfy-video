# ckos-comfy-video

Imagem de worker ComfyUI para a esteira de vídeo do CKOS (RunPod Serverless).

Não há Dockerfile próprio aqui, e isso é deliberado. Este repositório contém apenas um
workflow de CI que constrói o `Dockerfile` de
[`runpod-workers/worker-comfyui`](https://github.com/runpod-workers/worker-comfyui)
**sem modificação**, com um único build-arg trocado: a versão do ComfyUI.

## Por que existe

O `worker-comfyui` 5.8.7 (release mais recente em 2026-08-21) fixa **ComfyUI 0.29.0** —
suas notas dizem literalmente *"Pin ComfyUI to 0.29.0, build with CUDA 12.8, expand allowed
CUDA versions to 12.8–13.3"*. Essa versão não roda o que precisamos:

| Recurso | Entrou no ComfyUI | Em 0.29.0? |
|---|---|---|
| MiniMax H3 (suporte inicial) | v0.30.0 | não |
| H3 — VAE `int8_convrot` | v0.31.0 | não |
| H3 — correção de pico de memória | v0.32.0 | não |
| **LTX 2.5** | **v0.32.0** | **não** |
| LTX — correção de `float64` no decoder | v0.33.1 | não |

O `int8_convrot` não é detalhe: os arquivos que a documentação oficial do ComfyUI manda
baixar para o H3 chamam-se `minimax_h3_fl2va_pruned_int8_convrot.safetensors`. Em 0.30.0
eles simplesmente não carregam.

Por isso a imagem fixa **ComfyUI 0.33.1**.

## Por que não é um fork

Trocar um build-arg mantém a gente na trilha mantida pelo upstream. Um fork do Dockerfile
teria que ser re-mergeado a cada release do worker, para sempre, e é exatamente o tipo de
dívida que não se paga.

## O que a imagem contém

Somente o estágio `base` do Dockerfile upstream: ComfyUI 0.33.1, PyTorch 2.11.0+cu128,
o handler serverless do RunPod e o suporte a Network Volume. **Nenhum peso de modelo é
embutido** — os modelos vivem no Network Volume.

O alvo `base` é escolhido de propósito: o estágio `final` executa o estágio `downloader`,
cujo `MODEL_TYPE` padrão é `flux1-dev-fp8` — um modelo que o CKOS vetou por licença. Mirar
em `base` garante que ele nunca entre na imagem.

## Publicação

`ghcr.io/danielck01/ckos-comfy-video:0.33.1-base`

O build roda no GitHub Actions, não na máquina local: a imagem tem dezenas de GB e o push
sai de dentro da rede do GitHub. O `GITHUB_TOKEN` do runner já tem `packages: write`, então
não é preciso PAT nem escopo extra na conta.

Para reconstruir com outra versão: aba Actions → `build-and-push` → *Run workflow*, e
informar `comfyui_version` / `worker_ref`.

## Uso no RunPod

Endpoint serverless separado do de imagem, pool `BLACKWELL_96`, `min=0` / `max=1`, com
Network Volume anexado em CA-MTL-3.

Restrição de licença que decide o data center: a MiniMax H3 Community License (Seção I.5)
exclui União Europeia, Reino Unido, Coreia do Sul e Estados Unidos. O endpoint de vídeo
**não pode** rodar no `EU-RO-1` usado pela esteira de imagem.
