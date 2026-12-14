# The runtime is not neutral.

Closed ecosystems and post-training knowledge gaps degrade third-party models.

## Commercial harness coupling
- Proprietary runtimes act as entry funnels for in-house compute.
- Prompts and tool loops are hardcoded to proprietary token dialects.
- Zero incentive to adapt or optimize for external models.

## Post-training knowledge gaps
- Fine-tuning embeds strict behavioral priors and schema expectations.
- Optimal prompt recipes and call formats reside with training teams.
- Generic black-box harnesses inevitably trigger schema mismatch.

## Knowledge Flow Architecture

```
PRE-TRAINING (KNOWLEDGE)
[ World Knowledge ] --+
[ Code Syntax & APIs] -+--> [ Base Model Weights ]
[ Algorithms & Logic]-+           |
                                  v
POST-TRAINING INJECTION · PROCEDURAL ABILITIES & SCHEMA REFLEXES
[ How to use three.js ] [ How to use bash & zsh ] [ "read"/"write" need "path" ] [ Function calling JSON ]
           |                       |                         |                             |
           v                       v                         v                             v
+--------------------------------------------------------------------------------------------------+
| Post-Training Pipeline (SFT / DPO / RL)                                                          |
| Aligns weights to specific harness dialects, schema habits & execution patterns                  |
+--------------------------------------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| FINAL CHECKPOINT: Agentic Model Weights                            |
| • General Knowledge + Implicit Harness Priors & Reflexes           |
+--------------------------------------------------------------------+

➔ Result: The model performs best in runtimes that match the implicit harness assumptions seen during SFT.
```
