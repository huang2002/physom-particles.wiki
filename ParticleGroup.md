# ParticleGroup

```ts
/**
 * Type of options of {@link ParticleGroup}.
 */
interface ParticleGroupOptions<ParticleType extends BodyNode<any> = BodyNode<any>, Events extends WorldNodeEvents = WorldNodeEvents> extends WorldNodeOptions<Events> {
    /**
     * Particle count in this group.
     * @default 12
     */
    particleCount?: number;
    /**
     * The particle pool to use.
     */
    particlePool: Pool<ParticleType>;
    /**
     * The animation pool to use.
     * (No animation creation during initialization
     * if this is `null`.)
     */
    animationPool: Pool<Animation> | null;
}

/**
 * Class of particle groups.
 */
class ParticleGroup<ParticleType extends BodyNode<any> = BodyNode<any>, Events extends WorldNodeEvents = WorldNodeEvents> extends WorldNode<Events> {

    /**
     * Constructor of {@link ParticleGroup}.
     */
    constructor(options: ParticleGroupOptions<ParticleType, Events>);

    /**
     * The particle pool in use.
     */
    readonly particlePool: Pool<ParticleType>;

    /**
     * The animation pool in use.
     * (No animation creation during initialization
     * if this is `null`.)
     */
    readonly animationPool: Pool<Animation> | null;

    /**
     * Current particles.
     */
    readonly particles: ParticleType[];

    /**
     * Current animation.
     */
    animation: Animation | null;

    /**
     * Particle count in this group.
     * @default 12
     */
    particleCount: number;

    /**
     * Remove particles and animation.
     */
    clearParticleGroup(timeStamp: number): void;

    /**
     * Initialize particles and animation.
     */
    initParticleGroup(timeStamp: number): void;
}
```
