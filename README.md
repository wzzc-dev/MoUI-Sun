# MoUI-Sun

External lab for the experimental Sun CPU raster renderer. The renderer is
developed and validated here; the main [MoUI](https://github.com/wzzc-dev/MoUI)
repository keeps only the public `RendererFamily::Sun` and
`RendererBackendKind::SunRasterNative` compatibility surface plus the CLI
module mapping.

The initial migration branch bootstraps the lab from MoUI commit
`47f71a7416b986ee7f5413a82f92ee6c88c28a1b` and pins that commit as the sibling
MoUI checkout used by the workspace.

This repository does not publish modules, create releases, or claim
physical-desktop L3 evidence. Headless and CI results are behavior evidence
only.
