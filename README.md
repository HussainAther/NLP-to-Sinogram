NLP-to-Sinogram: Contextual Priors for RBYRCT
In traditional CT, the machine is "blind" to the patient's history. NLP-to-Sinogram bridges this gap by using Multimodal LLMs to convert clinical text into spatial sampling priors.

The Workflow

Semantic Parsing: The model ingests clinical notes (e.g., "Palpable mass, upper-outer quadrant, history of lobular carcinoma").

Probability Mapping: The LLM generates a Prior Probability Heatmap of the breast volume.

Stochastic Guidance: The RBYRCT engine uses this heatmap to prioritize the first 1,000 rays, clustering the "Finger of Light" on high-risk areas immediately.

Why it Matters

By using clinical context as a "scout scan," we achieve diagnostic-quality Contrast-to-Noise Ratios (CNR) with significantly fewer photons, effectively moving from "Floodlight" imaging to "Intelligent Interrogation."
