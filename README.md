# Useful empowerment approximation for its use in Learning Agents

Francisco Badia-Laguillo, Adrian Tormos, Sergio Alvarez-Napagao, Victor Gimenez-Abalos.

**Preprint, v1 (December 2026).** [Read the PDF](useful-empowerment-approximation.pdf)

Process (closed-loop) empowerment is a relevant measure for agency, with
promising uses for intrinsic motivation and reinforcement learning. However,
its prohibitive computational cost, especially in discrete environments, precludes
many of its applications to anything but toy examples and the smallest environ-
ments. We introduce a reformulation of process empowerment for Markovian dy-
namics under which the empowerment computation becomes tractable, and derive
from it a variant of the Alternating Blahut-Arimoto algorithm whose per-iteration
cost is polynomial in the number of states, actions and horizon compared to pre-
vious exponential in the horizon per-iteration cost, making empowerment a viable
signal in more complex environments. Moreover, we introduce even faster ap-
proximations of empowerment via early-stopping, showing that few iterations are
enough to compute empowerment to a reasonable precision, and a warm-start ini-
tialisation reusing other states’ empowerment information to hasten computation.
Across eight Minigrid environments, the resulting approximations reach a STARC
distance, a reward comparison metric, below 0.09 on a scale of 0 (best) to 2. For
our most optimized algorithm speedup against compared medians is at least 17 at
horizon 2, 170 for bigger horizons. Finally, an RL experiment is conducted show-
ing our Markovian ABA algorithm with warm-start and early-stop is suitable for
empowerment approximation in online model learning. This removes the com-
putational bottleneck that kept process empowerment out of online RL: a whole
training run takes at most about 5 minutes on one CPU thread, and results remain
almost as good as when using the true value of empowerment.

## Cite
```bibtex
@misc{badialaguillo2026useful,
  title  = {Useful empowerment approximations for its use in Learning Agents},
  author = {Badia-Laguillo, Francisco and Tormos, Adrian and Alvarez-Napagao, Sergio and Gimenez-Abalos, Victor},
  year   = {2026},
  note   = {Preprint},
  url    = {https://github.com/siscubl04/useful-empowerment-approximation}
}
```
