Notice: This page describes features that can only be used by mod developers using the Java programming language. **Content on this page covers unreleased features that are subject to change on a future release.**

***

`EntityHitbox` is an up-ported and upgraded version of **Wyrms of Nyrus's** & **Scape and Run: Parasites'** MultiHitboxEntities, and all calls made are now generic calls, meaning little code needs to be adjusted to implement into the entity.

This wiki page is assuming you do not know how to implement multiple hitboxes on an entity, and will include full instructions for both Minecraft and RealmEngine-specific steps in the process.

# EntityHitbox

```java
    EntityHitbox(Mob parent, float radius, float angle, float yOffset, float sizeXZ, float sizeY, float damageVulnerability, Predicate<DamageSource> damageSourceImmunityPredicate) {
```
In which:

- `parent` is the mob that owns this hitbox
- `radius` is the distance from the `parent`'s central hitbox
- `angle` is the direction from 0 for the position to revolve to. This is in radians, so 1.6 would rotate 90 degrees clockwise, and -1.6 would rotate 90 degrees counter clockwise. For reference, 1.6 puts the hitbox at the local (model) north of the entity, or "front"
- `yOffset` is the offset from the bottom of the entity's central hitbox.
- `sizeXZ` is the horizontal size of the hitbox.
- `sizeY` is the vertical size of the hitbox.
- `damageVulnerability` is the multiplier for damage receive when this part is attacked. `1.5` will increase taken damage by 50%, while `0.5` will halve the damage.
- `damageSourceImmunityPredicate` is a predicate (lambda) determining if the part should take damage or not.

`EntityHitbox` is the multipart object you attach to an entity. To call it, refer to the instance creation example:

```java
this.head = new EntityHitbox(this, 0.75f, 1.6f, 0.0f, 0.7f, 0.7f,1.5f);
```

## When Damaged
```java
setOnDamaged(Function<DamageDataObject, Entity> onDamaged)
```

When the hitbox specifically is damaged, code can be ran onto the parent entity. `DamageDataObject` stores both the DamageSource and Amount variables, so that conditional checks can be performed.

Example usage, where hitting an entity with a raw damage amount over 25% of the parent entity's max HP applies the slowness mob effect, but only invoked when the damage comes from a player:

```java
        this.head.setOnDamaged((damageSource) -> {
            if (damageSource.source().getEntity() instanceof Player && damageSource.amount() > (this.getMaxHealth() * 0.25f)) {
                this.addEffect(new MobEffectInstance(MobEffects.MOVEMENT_SLOWDOWN, 40, 1, false, false));
            }
            return this;
        });
```

## Quick Direction Reference

`EntityHitbox` includes an inner enum named `Direction` for quick reference. These are the radians for the usage in the `radius` parameter and should be used instead of hardcoded values in case if the backend of EntityHitbox updates to use a directly precise degree, for example.

```java
   public enum Direction {
        WEST(0.0f),
        NORTH_WEST(0.8f),
        NORTH(1.6f),
        NORTH_EAST(2.4f),
        EAST(3.2f),
        SOUTH_EAST(-2.4f),
        SOUTH(-1.6f),
        SOUTH_WEST(-0.8f)
        ;

        private final float angle;

        Direction(float angle) {
            this.angle = angle;
        }

        public float getAngle() {
            return angle;
        }
    }
```