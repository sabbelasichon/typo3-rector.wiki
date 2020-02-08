There is an explanation of how the basics work over in the [Rector Parent repository](https://github.com/rectorphp/rector/blob/master/docs/HowItWorks.md).

Here we'll show common patterns used in creating the TYPO3 rectors.

## Adding a line before or after the node

You can add a line before or after the current node by using:

```php
$this->addNodeBeforeNode($newNode, $node);

$this->addNodeAfterNode($newNode, $node);
```

## Adding a blank line

Adding a blank line can be done using a `\PhpParser\Node\Stmt\Nop` instance:

```php
use PhpParser\Node\Stmt\Nop;

$this->addNodeBeforeNode(new Nop(), $node);

$this->addNodeAfterNode(new Nop(), $node);
```
