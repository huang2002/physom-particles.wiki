# ParticleManager

```ts
/**
 * Type of particle group processors.
 */
type ParticleGroupProcessor<ParticleType extends BodyNode<any>, Events extends WorldNodeEvents> = (particle: ParticleGroup<ParticleType, Events>) => void;

/**
 * Type of options of {@link ParticleManager}.
 */
type ParticleManagerOptions<ParticleType extends BodyNode<any>, Events extends WorldNodeEvents> = Partial<{
    /**
     * The particle pool to use.
     * @default
     * new Pool({
     *     create: ParticleManager.createDefaultParticle,
     * })
     */
    particlePool: Pool<ParticleType>;
    /**
     * The animation pool to use.
     * (No animation creation during initialization
     * if this is `null`.)
     * @default
     * new Pool({
     *     create: () => (
     *         new Animation(ParticleManager.defaultAnimationOptions)
     *     ),
     *     clear(animation) {
     *         animation.listenerMap.clear();
     *     },
     * })
     */
    animationPool: Pool<Animation> | null;
    /**
     * The initializer of particle groups.
     * @default ParticleManager.initParticleGroup
     */
    initParticleGroup: ParticleGroupProcessor<ParticleType, Events> | null;
    /**
     * The clearer of particle groups.
     * @default ParticleManager.clearParticleGroup
     */
    clearParticleGroup: ParticleGroupProcessor<ParticleType, Events> | null;
}>;

/**
 * Class of particle managers.
 */
class ParticleManager<ParticleType extends BodyNode<any> = BodyNode<any>, Events extends WorldNodeEvents = WorldNodeEvents> {
    /**
     * Default options of particles.
     * @default
     * {
     *     vertices: Vertices.createRectangle(10, 10),
     *     airFriction: 0.01,
     * }
     */
    static defaultParticleOptions: BodyNodeOptions<any>;

    /**
     * The minimum value of default speed. (inclusive)
     * @default 0.1
     */
    static defaultSpeedFloor: number;

    /**
     * The maximum value of default speed. (exclusive)
     * @default 0.6
     */
    static defaultSpeedCeiling: number;

    /**
     * The default color choices of particles.
     */
    static defaultColors: string[];

    /**
     * Default animation options.
     */
    static defaultAnimationOptions: AnimationOptions<AnimationEvents>;

    /**
     * Default particle creator.
     */
    static createDefaultParticle: () => BodyNode<any>;

    /**
     * Default particle group initializer.
     */
    static initParticleGroup: ParticleGroupProcessor<any, any>;

    /**
     * Default particle group clearer.
     */
    static clearParticleGroup: ParticleGroupProcessor<any, any>;

    /**
     * Constructor of {@link ParticleManager}.
     */
    constructor(options?: ParticleManagerOptions<ParticleType, Events>);

    /**
     * The particle pool in use.
     */
    readonly particlePool: Pool<ParticleType>;

    /**
     * The particle group pool in use.
     */
    readonly particleGroupPool: Pool<ParticleGroup<ParticleType, Events>>;

    /**
     * The animation group pool in use.
     * (No animation creation during initialization
     * if this is `null`.)
     */
    readonly animationPool: Pool<Animation> | null;

    /**
     * Current particle groups.
     */
    readonly particleGroups: ParticleGroup<ParticleType, Events>[];

    /**
     * Create an initialized particle group.
     */
    createParticleGroup(): ParticleGroup<ParticleType, Events>;

    /**
     * Clear the given particle group and recycle it.
     */
    removeParticleGroup(group: ParticleGroup<ParticleType, Events>): void;

    /**
     * Remove all particle groups in `particleGroups`.
     */
    clearParticleGroups(): void;
}
```
