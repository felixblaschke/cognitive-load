# Cognitive Load

An agent skill that helps AI agents measure and lower how hard code or text is for a human to read.

## Why

Things with lower cognitive load are easier to understand. Instead of guessing whether something feels "hard to follow," this skill gives the agent a clear way to check how much a reader has to hold in their head at once.

## Install

```bash
npx skills add felixblaschke/cognitive-load
```

## The model

A function can be hard to sum up because it does too many things. Even in a short function, one line can be hard to read because you have to keep other context and concepts in your head for that line to make sense. The model splits these two problems:

- **Scope Cognitive Load (SCL):** How many single steps a reader must hold together in their head to see a function, section, or text as one whole.
- **Contextual Cognitive Load (CCL):** How much context and how many concepts a reader must keep in their head for one line or sentence to make sense.

## Examples

### Explanation (from Wikipedia)

> In the theory of computational complexity, the travelling salesman problem (TSP) asks the following question: "Given a list of cities and the distances between each pair of cities, what is the shortest possible route that visits each city exactly once and returns to the origin city?" It is an NP-hard problem in combinatorial optimization, important in theoretical computer science and operations research.
>
> The travelling purchaser problem, the vehicle routing problem and the ring star problem[1] are three generalizations of TSP.
>
> The decision version of the TSP (where given a length L, the task is to decide whether the graph has a tour whose length is at most L) belongs to the class of NP-complete problems. Thus, it is possible that the worst-case running time for any algorithm for the TSP increases superpolynomially (but no more than exponentially) with the number of cities.

**Optimized (lower SCL and CCL)**

> The travelling salesman problem (TSP) asks for the shortest round trip through a list of cities. Given the distances between every pair of cities, the route must visit each city once and return to the start.
>
> Finding this route gets much harder as the number of cities grows.
>
> - For the formal complexity results, see **Complexity** below.
> - For broader problems built on TSP, see **Generalizations** below.
>
> **Complexity**
>
> TSP is an NP-hard problem in combinatorial optimization. It is important in theoretical computer science and operations research.
>
> There is also a yes/no version (the decision version): given a length L, is there a valid route with length at most L? That version is NP-complete.
>
> Because it is NP-complete, no fast general algorithm is known. As the number of cities grows, the worst-case runtime of any algorithm may grow faster than any polynomial (superpolynomially), though no faster than exponentially.
>
> **Generalizations**
>
> Three problems generalize TSP: the travelling purchaser problem, the vehicle routing problem, and the ring star problem.

- **Lower SCL in the overview:** A reader who only wants to know what TSP is can stop after the first two paragraphs. Formal complexity and generalizations move into their own sections.
- **Lower CCL per sentence:** The overview avoids jargon, keeps the same terms ("cities" and "route" instead of switching to "graph" and "tour"), and explains the link between NP-completeness and superpolynomial growth right where it is used.

### Traveling Salesman Code

```js
function getPermutations(arr) {
  if (arr.length <= 1) return [arr];
  const result = [];

  for (let i = 0; i < arr.length; i++) {
    const current = arr[i];
    const remaining = arr.slice(0, i).concat(arr.slice(i + 1));
    for (const perm of getPermutations(remaining)) {
      result.push([current, ...perm]);
    }
  }
  return result;
}

function tspBruteForce(distMatrix, start = 0) {
  const n = distMatrix.length;
  const otherCities = [];
  for (let i = 0; i < n; i++) {
    if (i !== start) otherCities.push(i);
  }

  let bestCost = Infinity;
  let bestRoute = null;

  for (const perm of getPermutations(otherCities)) {
    const route = [start, ...perm, start];
    let cost = 0;

    for (let i = 0; i < n; i++) {
      cost += distMatrix[route[i]][route[i + 1]];
    }

    if (cost < bestCost) {
      bestCost = cost;
      bestRoute = route;
    }
  }

  return { bestCost, bestRoute };
}

// Example usage
const distances = [
  [0, 10, 15, 20],
  [10, 0, 35, 25],
  [15, 35, 0, 30],
  [20, 25, 30, 0],
];

const { bestCost, bestRoute } = tspBruteForce(distances, 0);
console.log("Shortest cost:", bestCost);
console.log("Shortest route:", bestRoute.join(" -> "));
```

**Optimized Code (lower SCL and CCL)**

```js
function findShortestRoute(distances, start = 0) {
  const routes = allRoundTrips(distances.length, start);
  let best = { route: null, cost: Infinity };

  for (const route of routes) {
    const cost = routeCost(route, distances);
    if (cost < best.cost) best = { route, cost };
  }

  return best;
}

function routeCost(route, distances) {
  let total = 0;

  for (let i = 0; i < route.length - 1; i++) {
    const from = route[i];
    const to = route[i + 1];
    total += distances[from][to];
  }

  return total;
}

function allRoundTrips(cityCount, start) {
  const otherCities = [];

  for (let city = 0; city < cityCount; city++) {
    if (city !== start) otherCities.push(city);
  }

  return permutations(otherCities).map((order) => [start, ...order, start]);
}

function permutations(items) {
  if (items.length <= 1) return [items];

  const results = [];

  for (let i = 0; i < items.length; i++) {
    const first = items[i];
    const rest = items.filter((_, index) => index !== i);

    for (const restOrder of permutations(rest)) {
      results.push([first, ...restOrder]);
    }
  }

  return results;
}

// Example usage
const distances = [
  [0, 10, 15, 20],
  [10, 0, 35, 25],
  [15, 35, 0, 30],
  [20, 25, 30, 0],
];

const { cost, route } = findShortestRoute(distances, 0);
console.log("Shortest cost:", cost);
console.log("Shortest route:", route.join(" -> "));
```

- **Lower SCL in the main function:** `findShortestRoute` comes first and takes 7 steps instead of 16. Building round trips, calculating a route's cost, and generating permutations each live in a small helper you only need to read if you want the details.
- **Lower CCL per line:** `routeCost` loops up to `route.length - 1` instead of relying on `n` from earlier, names `from` and `to` instead of nesting array lookups, and `permutations` uses `filter` instead of `slice` + `concat`.
