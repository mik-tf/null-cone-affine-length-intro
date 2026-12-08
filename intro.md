---
title: 'How far can light twist a shape? `\\[1.2ex]\large\itshape`{=latex} An introduction to Affine length bounds the conformal excursion on a null cone: a sharp focusing inequality'
description: "Introduction without equations: how far a gravitational wave can distort a flash of light, why its shape traces a hyperbolic-plane path whose length measures the distortion, and what is proved. This version is a correction: the clock is the distance a bundle of rays needs to grow to its final size, not a limit before the rays cross, and the text no longer calls the distortion gravitational memory."
author: "Michaël Perreault"
date: "2026-12-08"
format: "article"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "How far can light twist a shape?"
header-includes:
  - \usepackage{float}
  - \floatplacement{figure}{H}
---

DOI of this text: [doi:10.5281/zenodo.24576187](https://doi.org/10.5281/zenodo.24576187)

This is an introduction to the research paper *Affine length bounds the conformal excursion on a null cone: a sharp focusing inequality* [Per26], by the same author. The paper has the proofs. This note has the idea. No equations are needed to follow it. It makes no claim the paper does not make, and it says which claims are proved and which are only computed.

# A flash of light

Switch on a lamp for an instant. The light spreads out in every direction at once. Picture each ray as a thin thread. Together the threads form a growing sphere of light. Physicists call the whole surface, stretched out through time, a **light cone**.

At first the sphere is perfectly round. Now suppose a gravitational wave passes through. A gravitational wave squeezes space in one direction and stretches it in the other, then reverses. The sphere of light feels it. A round balloon turns into an egg. A moment later it is squeezed the other way.

Some of this distortion fades when the wave has gone. But not all of it has to. The paper calls the net change of shape the *excursion*. For weak waves, far from the source, it reduces to what physicists call linear gravitational memory. The paper does not call it memory, because the memory of the full theory is a different effect.

![A ring of light rays, before, during and after a gravitational wave. The dashed circle is the round shape. A little distortion stays at the end. Sketch, not computed.](figures/intro_fig1_egg.png){width=95%}

The question of the paper is simple to ask. **How much can the shape of the light be distorted?**

# One point for every shape

Here is the picture that makes the question easy to handle.

Forget the size of the sphere for a moment and look only at its shape: round, slightly egg-like, very long and thin, and so on. Every possible shape can be given a single address. The set of all addresses is a well-known curved surface called the **hyperbolic plane**. Draw it as a disk. The centre is the perfectly round shape. The farther out a point lies, the more stretched the shape it stands for.

Now follow one ray as it travels outward. At each moment the shape of the light around it is some point on the disk. As the light moves on, the point moves. So the whole trip draws a **path** on the hyperbolic plane.

![Every point of the disk is a possible shape. The path starts at the round sphere and wanders as the light travels outward. Sketch, not computed.](figures/intro_fig2_path.png){width=55%}

The length of that path is the total distortion the light has suffered along the way. A short path means the shape barely changed. A long path means it was bent and twisted a lot, even if it ended up near where it began.

# Gravity sets a clock

Gravity does something to light that matters here: it **focuses** it. Rays that are spreading apart can slow their spreading, and they never speed it up.

Follow one ray and the thin bundle of light around it while the bundle is still spreading, from a small starting size up to its final size. How far along the ray does one have to go to get there? We call that distance, measured in units of the final size, the **clock** of the ray. (The paper's name for it is the affine length. Its scale is fixed by how fast the bundle spreads at the start.) With no distortion at all the clock has its smallest value. That value is just under 1 when the starting size is small.

There is a catch, and it is the heart of the matter. Twisting the shape costs something. The more the shape is distorted along the way, the more the rays are focused, the more slowly they spread, and the longer the trip to the final size. Distortion uses up clock.

# The result: an exact limit

Put the two ideas together and you get a trade. Distortion uses up clock, so for a given clock there is a ceiling on how much distortion is possible.

The paper gives that ceiling **exactly**. Two numbers go in: the clock, and the starting size, which is how small the bundle is, compared with its final size, when we start to follow it. For each pair there is one precise number: the largest total distortion a ray can have. As the starting size shrinks, the ceiling rises without limit (for any clock above 1), so the starting size cannot be left out. The paper writes the ceiling as a closed formula, and it proves three things about it.

- **It is a true limit.** No ray beats it.
- **It cannot be improved.** Nothing smaller works as a limit for all rays. The formula is the best possible.
- **No ray reaches it, and there is one way to come close.** There is exactly one way to come as close as you like to the ceiling. It is to follow, more and more closely, a path where the shape changes fastest when the ray has the least distance left to go. Each stretch of the path is done at a speed set by the distance still to go. That limiting path is itself not allowed: on it the bundle stops spreading just as it reaches the final size.

Turn the statement around and it reads like a rule of thumb. **A big change of shape needs a long clock.** If the shape changes a lot on the way, the bundle needs a long clock to reach its final size. For a given starting size, a short clock allows only a small change of shape. By itself this does not say that the rays ever cross.

![The largest possible distortion for each clock value. The blue line is the exact bound. The grey line is the elementary bound that follows in a few lines from the focusing equation (Section 5 of the paper). The gap between them is the gain. The rough version of [Cha26] lies well above both and is not drawn. Computed from the paper's closed formula, with the starting size set to one part in a thousand.](figures/intro_fig3_bounds.png){width=80%}

The first version of the result is for **one ray**: follow a single thread and bound its path. A second result, for the **whole cone** at once, is also proved. It averages the distortion over all the rays of the cone, and it contains the older, classical bound on the area of the cone as the special case where there is no distortion at all. Whenever there is some distortion, the new bound is stronger.

# What is new

The setting comes from a recent paper by Chandrasekaran [Cha26] on a quantum-gravity approach. The source paper already has a bound of this kind. It was written for another purpose and is not sharp. We call it the rough version. The paper [Per26] gives the exact one and checks what follows. All of this is **proved**, unless stated otherwise.

- **The exact formula.** The best possible limit, in closed form, with the one path that comes close to it. At a clock of 2 and a starting size of one part in a thousand, the rough version allows about **16.5 times** as much distortion as the exact limit. (This is read from a table in the paper, computed from the exact formula.)
- **The small-excess law.** For a clock only slightly above its smallest value, the allowed distortion shrinks in an explicit way.
- **The whole-cone version.** The bound for all rays together, as described above.
- **A necessary logarithm.** The source paper bounds the distortion over a patch of the cone, and its bound grows like the logarithm of the clock budget. The paper proves that this logarithm cannot be avoided: no correct bound on a patch can grow more slowly.
- **A prefactor that is too loose.** The same patch bound also carries a large leading factor. The paper proves that it is too loose: as the clock budget grows, the ratio of the source paper's bound to the sharp patch bound tends to a limit, about **10.6**, **58.4** and **393** when the starting size is 0.1, 0.01 and 0.001. For clock budgets per unit area between a thousand and a trillion, the paper's computations put that ratio at about **9**, **54** and **370**. Those finite-range values are **computed**, not proved, and the paper labels them that way. This is not a criticism of the source paper's bound, which was written for another purpose.
- **A gap in a side check.** The source paper includes a one-loop consistency check. One sentence in it, as the paper reads it, does not follow from the clock alone. The paper gives an explicit family of rays for which the clock barely exceeds its smallest value while a term that the sentence has to control grows without limit. The paper is careful about what this says. It is a gap in a sentence of a side check. It is **not** a counterexample to the source paper's main finiteness argument, and the paper does not claim the sentence is false: the bound in it can still hold for another reason. The paper does not show that the family lies in the range where the side check applies, and it says it may have misread the role of that step.
- **Any dimension.** The same bound holds for spacetimes with more than three space dimensions, with a simple change of constant that depends on the dimension.
- **Matter.** The bound still works when matter is present, as long as the matter never has negative energy along the rays (the null energy condition). Matter that carries energy through the cone uses up part of the clock, and the distortion shares what is left. This is sharp in each of its two parts taken separately. It is not sharp for both together, and the paper says so.

# Why it matters

The source paper has bounds of this kind in its Appendix D, where they serve another purpose. They are not sharp. The exact limit shows how much room they leave, and it can be reused wherever a number is needed in place of the word "bounded". The source paper's main finiteness argument does not use these bounds, as the paper reads it. A later comment, cited in the paper, disputes that argument, and the paper takes no position on it.

There is a cleaner reading too. The result is a **focusing inequality**: a clear statement of how gravity's pull on light limits how much a beam can change its shape. Focusing is one of the oldest ideas in general relativity. Here it gets an exact, quantitative form.

Finally, the core of the main theorem, the inequality that the whole formula rests on, has been **checked by computer in Lean**, a program that verifies a proof line by line. It is the only part formalised so far, and the standard Lean axioms are all it uses. The rest of the paper is checked the usual way, by proof and by numerical computation.

# What this note does not do

It does not prove anything. If you want to see why the formula is exactly right, the proofs are in the paper. It also does not say more than the paper does: every item above marked proved is proved there, and every number marked computed is computed there.

# Where to go next

- The paper itself [Per26], with the proofs.
- The source of the setting [Cha26].
- The geometric view of light and the hyperbolic plane used here comes from Jason Glowney's *Arithmoí*, Book 1 [Glo23].

# Acknowledgements {-}

We are grateful to Jason Glowney, whose geometric treatment of light, the light cone and hyperbolic curvature in *Arithmoí*, Book 1, led us to the hyperbolic-plane view of null data on which the paper is built.

# Use of AI {-}

Claude (Anthropic) was used in November and December 2026, under the author's direction, for drafting, figures and checks.

# Read the research paper {-}

```{=latex}
\raggedright
```

The full paper, with the proofs, is *Affine length bounds the conformal excursion on a null cone: a sharp focusing inequality*, by Michaël Perreault.

DOI: [doi:10.5281/zenodo.24572220](https://doi.org/10.5281/zenodo.24572220)

# References {-}

[Cha26] V. Chandrasekaran, *An algebraic quantization of gravity from the null cone*, 2026, [arXiv:2611.34924v1](https://arxiv.org/abs/2611.34924v1).

[Glo23] J. Glowney, *Arithmoí: A Study of Mathematical Cohesiveness in Physics and Metaphysics*, Book 1, First Edition, Athene Noctua, 2023.

[Per26] M. Perreault, *Affine length bounds the conformal excursion on a null cone: a sharp focusing inequality*, 2026, Zenodo. [doi:10.5281/zenodo.24572220](https://doi.org/10.5281/zenodo.24572220).

# Correction (v1.0.4) {#correction}

Version 1.0.3 described the clock wrongly. It said the clock is how far a cone can run before its rays cross, and that distortion makes the rays cross sooner. The paper does not say that. The clock is the distance a ray and the thin bundle of light around it need, while the bundle is still spreading, to grow from the starting size to the final size. Distortion makes that distance longer. The result does not say that rays ever cross. The label under Figure 3 is corrected in the same way.

Five more statements of version 1.0.3 are corrected. It called the lasting distortion gravitational memory; the paper does not use that name for it. It said there is one ceiling for each clock; the ceiling also depends on the starting size. It said one extreme case reaches the ceiling; no ray reaches it. It called the grey line of Figure 3 an older bound; it is the elementary bound that the paper derives itself. And it said the exact limit shows how safe the source paper's finiteness argument is; as the paper reads it, that argument does not use these bounds, and the paper takes no position on the argument. The items on the gap in a side check and on matter now carry the conditions and cautions that the paper states. The numbers are unchanged, except that "about 16 times" is now "about 16.5 times". All of these statements also stood in versions 1.0 to 1.0.2.

**Correction (v1.0.3).** Versions 1.0 to 1.0.2 said that the looseness of the source paper's leading factor was computed only and rested on a law that was not proved. The paper proves that law and the limit of the ratio (since its version 1.1.0). Only the finite-range values are computed. Version 1.0.3 made this change without saying so.
