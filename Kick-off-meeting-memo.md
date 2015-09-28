### Gepard Graphics

**Kick-off meeting**,
Szeged
2015

Attendees: _Gábor Ábrahám_ ([abrhm](https://github.com/abrhm)), _Dániel Bátyai_ ([dbatyai](https://github.com/dbatyai)), _Zsolt Borbély_ ([bzsolt](https://github.com/bzsolt)), _Tamás Czene_ ([tczene](https://github.com/tczene)), _Péter Gál_ ([elecro](https://github.com/elecro)) _Kristóf Kosztyó_ ([kkristof](https://github.com/kkristof)), _Szilárd Ledán_ ([szledan](https://github.com/szledan))

---

* Discuss main goals
  * Create an opensource 2D Graphics Engine.
  * Using _BSD-2 license_ since it is well known and easy to use by the adopters.
  * We don’t want to compete with others. We would like to keep it as an experimental project to let us do research and find ways to improve 2D rendering.
  * This project is based on [TyGL](https://github.com/szeged/TyGL).
* API overview
  * _Canvas 2D_ seems like a good starting point since it provides the most basic 2D features. In the future there might be other supported APIs.
  * Incremental API development.
    * Avoid being overwhelmed by features in the very beginning.
  * http://www.w3.org/TR/2dcontext/
* Library overview
  * We only support _OpenGLES 2.0_ for now. In the future we plan to support other graphical back-ends (_OpenGL_, _Vulkan_, etc.) as well.
  * Current development platform is _x86 Linux_. Other planned platforms are _ARM Linux_ and _Windows_ (desktop and embedded).
  * Some important developer tools we plan to use are _c++11_ and _python 2.7_.
* Using CI to provide better code
  * We've set up the CI during the meeting.
  * _Travis CI_: https://travis-ci.org/GepardGraphics/gepard.
* Contribution and review process
  1. Fork the repository, and create a branch with the modification.
    * All commits need to contain a Sign-Off.
  2. Create Pull Request for the branch.
  3. Two _lgtm_'s are required in order to merge the PR.

Thanks for participating.