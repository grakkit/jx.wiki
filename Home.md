Overview | [Item](https://github.com/hb432/grakkit/wiki/Item)

# What Is JX?
JX is a utility library designed to make dealing with minecraft-y things in JS a much simpler task. Generally, if you want to do anything fancy in Minecraft with JS, you'll be struggling with Javadocs, classes, enums, and other so-called "alien concepts" on a day-to-day basis -- but not with JX. At least, that's the idea.

# Wrappers
When it comes down to it, JX is a lot like jQuery in that it allows for chained calls. Take this for example:
```
/js $(self.itemInHand).name('Ultra Sword').enchantment('sharpness', 10);
```
This one will take the item in your hand, rename it to "Ultra Sword", and add sharpness X onto it. The simplicity of going from function to function, editing the base object along the way, is what makes JX so powerful and easy to use.