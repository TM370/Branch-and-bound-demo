# Branch & Bound — Integer Programming Lab

An interactive, dependency-free web application demonstrating the Branch-and-Bound algorithm for a two-variable integer linear program.

## Run locally
Open `index.html` in a modern browser. No build step or server is required.

## Publish as a GitHub Pages website
1. Create a new repository on GitHub (for example, `branch-and-bound-demo`).
2. Upload `index.html` and this `README.md` to the repository's root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/(root)`, then click **Save**.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages settings, usually as `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## What it demonstrates
- Editable objective function and `≤` constraints.
- Continuous LP relaxation by checking feasible boundary intersections.
- Branching on fractional variables using floor/ceiling constraints.
- Bounding, infeasibility detection, and pruning against the incumbent.
- Interactive SVG search tree, node inspection, step-by-step execution, and final results.

## Scope
This is an educational 2-variable maximization implementation. It accepts non-negative objective and constraint coefficients, non-negative variables, and `≤` constraints. The LP relaxation is solved by enumerating pairwise intersections of constraint boundaries, which is appropriate for this small 2D demonstration but is not intended as a general-purpose industrial LP solver.
