Here are a few pre-made effects I made using the particle system. These are meant to be examples of how some effects are made and serve as inspiration or a basis for other effects you might make. I encourage you to play round with different properties of each effect, change the generator shape, change the color or scale animation, change the expansion, or anything property, and see what happens!

## Fire

Placeholder text.

## Rain

Placeholder text.

## Fireflies

Placeholder text.

## Rainbow Swirl

Placeholder text.

## Stars

```ts
const stars = new ParticleSystem(0,0.02,400) // Creates a particle system at the time 0 and produces particles for 0.02 beats
stars.generator.name = "StarsPS"; // Gives the name "StarsPS" to the parent track of all particles
stars.generator.shape = "Sphere"; // Changes the generator shape to "Sphere"w
stars.generator.expansion = 7500; // The starting position of the particles will be 7500 units from the center of the sphere
stars.particle.distance = 7500; // The particles end 7500 units from the middle of the sphere
stars.particle.life = 1000; // The particles will last for 1000 beats.
stars.particle.animate.scale = [7.5,7.5,7.5] // The scale of each particle will be [7.5,7.5,7.5]
stars.particle.animate.color = [100,100,100,100] // The scale of each particle will be [100,100,100,100]
stars.push(); // Make the particle system
```

## Explosion

Placeholder text.