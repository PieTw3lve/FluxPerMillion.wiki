## 🌀 Flux
Flux is a core mechanic in **FluxPerMillion** that tracks the environmental impact of players’ actions. A player’s Flux value rises with polluting activities and falls with eco-friendly ones. The server's overall environmental health reflects the total Flux values of all players. Effectively managing Flux is essential to maintaining a sustainable game environment.

## 🌲 Eco-Friendly Actions
Eco-Friendly actions reduce a player’s Flux and have a positive impact on the environment.
- Breaking Campfires
- Breaking Torches
- Growing Crops
- Growing Trees
- Loading Compost Bins
- Populating Endangered Animals
- Spreading Grass

## ☢️ Polluting Actions
Polluting actions increase a player’s Flux and have a negative impact on the environment.
- Boosting with Elytra
- Brewing Potions
- Burning Blocks
- Burning Fuel
- Cutting Down Trees
- Excessive Fishing
- Explosions
- Launching Fireworks
- Leaving Items On The Ground
- Mining Coal
- Overclocking Minecarts
- Overpopulation of Animals
- Placing Campfires
- Placing Torches
- Surge Boosting Minecarts
- Throwing Splash, Lingering Potions, or Bottle o' Enchanting
- Using Flint and Steel

## 🧱 Smelting
This table lists the emission rates for various materials when used as fuel in a furnace. The emission represents the percentage of undesirable Flux generated compared to the base value. Lower percentages are better, as they indicate less Flux is emitted. Any item not included in the table below has a default Flux Emission value of **100%**.
| Material           | Flux Emission | Material              | Flux Emission |
| ------------------ | ------------- | --------------------- | ------------- |
| Blaze Rod          | 10%           | Lava Bucket           | 40%           |
| Bamboo             | 80%           | Dried Kelp Block      | 80%           |
| Oak Log            | 80%           | Stripped Oak Log      | 80%           |
| Oak Wood           | 80%           | Oak Sapling           | 80%           |
| Spruce Log         | 80%           | Stripped Spruce Log   | 80%           |
| Spruce Wood        | 80%           | Spruce Sapling        | 80%           |
| Birch Log          | 80%           | Stripped Birch Log    | 80%           |
| Birch Wood         | 80%           | Birch Sapling         | 80%           |
| Jungle Log         | 80%           | Stripped Jungle Log   | 80%           |
| Jungle Wood        | 80%           | Jungle Sapling        | 80%           |
| Acacia Log         | 80%           | Stripped Acacia Log   | 80%           |
| Acacia Wood        | 80%           | Acacia Sapling        | 80%           |
| Dark Oak Log       | 80%           | Stripped Dark Oak Log | 80%           |
| Dark Oak Wood      | 80%           | Dark Oak Sapling      | 80%           |
| Cherry Log         | 80%           | Stripped Cherry Log   | 80%           |
| Cherry Wood        | 80%           | Cherry Sapling        | 80%           |
| Mangrove Log       | 80%           | Stripped Mangrove Log | 80%           |
| Mangrove Wood      | 80%           | Mangrove Roots        | 80%           |
| Mangrove Propagule | 80%           | Charcoal              | 80%           |
| Coal               | 250%          | Coal Block            | 250%          |

## 🛠️ Custom Mechanics
### Minecarts
<details>
<summary> Surge Boost </summary>
<h5> Right-clicking on coal while riding in a minecart grants a temporary speed boost. </h5>
</details>
<details>
<summary> Overclock </summary>
<h5> Right-clicking a coal block while in a minecart activates the overclock effect, which temporarily increases the minecart's maximum speed. </h5>
</details>

## 🌪️ Environmental Events
Environmental events occur when Flux levels reach certain thresholds. High Flux levels may trigger disasters or impose debuffs. Conversely, low Flux levels can reward players with bonuses for their eco-friendly actions.

### Example Disasters
<details>
<summary> Blizzard </summary>
<h5> Freezing cold storms that will literally freeze mobs and players in solid ice, mobs can be thawed out after the storm, you will need a fire to keep warm. </h5>
<p> <img src="https://github.com/PieTw3lve/FluxPerMillion/blob/main/docs/img/deadlydisasters/blizzard.gif" width="500"> </p>
</details>
<details>
<summary> Lava Geysers </summary>
<h5> A burst of lava launches you through the pits of the nether burning to the touch. </h5>
<p> <img src="https://github.com/PieTw3lve/FluxPerMillion/blob/main/docs/img/deadlydisasters/lava_geysers.gif" width="500"> </p>
</details>
<details>
<summary> Tornado </summary>
<h5> Wind rapidly spins pulling blocks and all entities around in this cyclone throwing them far and high in the sky. </h5>
<p> <img src="https://github.com/PieTw3lve/FluxPerMillion/blob/main/docs/img/deadlydisasters/tornado.gif" width="500"> </p>
</details>