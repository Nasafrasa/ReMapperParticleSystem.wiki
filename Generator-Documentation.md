### `time`

The time (in beats) when the generator starts generating particles.
```ts
PS.generator.time = 8; // The generator will start producing particles at beat 8
```

### `duration`

The duration (in beats) of how long the generator will produce particles for.
```ts
PS.generator.duration = 16; // The generator will produce particles for 16 beats
```

### `amount`

The amount of particles produced during the duration of the generator.
```ts
PS.generator.amount = 1000; // The generator will produce 1000 particles over its lifetime
```

### `shape`

The shape of the generator. `"Point"` creates particles from one point and fires them in any direction. `"Direction"` creates particles and fires them in one direction, however adjusting the `expansion` value expands the area of possible end points of each particle. `"Field"` creates particles in a field where each particle has its own start and end point within the specified area.
```ts
PS.generator.shape = "Direction"; // The generator's type will be set to "Direction"
```

### `type`

The type of particles the generator produces, currently can only produce walls.
```ts
PS.generator.type = "Wall"; // The generator will produce walls as particles
```

### `position` (Redundant)

Sets the position of the generator by animating the position of the parent track of all particles.
```ts
PS.generator.position = [0,0,20]; // The generator will have a position of [0,0,20]
```

### `rotation` (Redundant)

Sets the rotation of the generator by animating the rotation of the parent track of all particles.
```ts
PS.generator.rotation = [-90,0,45]; // The generator will have a rotation of [-90,0,45]
```

### `scale` (Redundant)

Sets the scale of the generator by animating the scale of the parent track of all particles.
```ts
PS.generator.scale = [10,5,10]; // The generator will have a scale of [10,5,10]
```

### `expansion`

Expands (or shrinks if set to negative) the possible area particles can end in, only affects the generator if it's type is set to `"Direction"`.
```ts
PS.generator.expansion = 5; // The generator will have an expansion area of 5
```

### `name`

Names the parent track of all particles, defaults to `"ParticleSystem"`. Use this when making more than one particle system in your map to avoid overlapping track names.
```ts
PS.generator.name = "FirePS"; // The generator's parent track name will be set to "WaterPS".
```
