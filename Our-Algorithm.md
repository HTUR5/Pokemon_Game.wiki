The agent's starting node is being determined by the most valuable pokemon. <br>
We implement the Pokemon Game by a greedy algorithm:  <br>
By using Dijkstra's algorithm (which is implemented in the short_path function), <br> 
each available agent calculates the shortest path to the closest available pokemon. <br>
iterating over all the agents, if they are on an edge which a pokemon is lying on, we call the move function and try to "catch" the pokemon.
