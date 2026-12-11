# Pretty Good Weights
## Source Code and Model Internals

Pretty Good Weights is a 1,066-page book that contains Qwen2.5-0.5B-Instruct as printed data. The pages carry the four-bit weights, tokenizer, and human-readable source code to recover the model and run it offline.

[Download the Qwen edition](https://github.com/johworks/pretty-good-weights/releases/tag/qwen-2026.12). The 420 MB interior PDF contains the complete book. The release also includes the full-wrap cover, source archive, and SHA-256 checksums.

The project draws on Philip Zimmermann’s *PGP Source Code and Internals*, published by MIT Press in 1995. [Zimmermann’s preface](https://www.philzimmermann.com/EN/essays/BookPreface.html)

## Recover the model

Start on page 5. The instructions show how to transcribe and compile the reader, scan the optical pages, verify the resulting files, and run the model. The source archive also contains an automated reconstruction from the visible PDF pages. It recovered the exact model and tokenizer and ran the printed test prompt offline with 92 optical pages withheld.

The source archive records Qwen’s upstream revision, the weight representation, the benchmark results, and the licenses. The publication and project source use Apache 2.0. Bundled components retain their own license notices.
