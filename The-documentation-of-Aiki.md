From SetTimeWastingSites.svelte:

```
<!-- 
  TODO: Description goes here
  Used in / Parent components: /src/Pages/Settings.svelte
 -->
```


The functions themselves in svelte could certainly use more parameter comments:

For svelte:
```
  /** @type {number} The age of the user */

```


For javascript:
```
/**
 * Calculates the total price of items.
 * @param {number} price - The unit price of the item.
 * @param {number} quantity - How many items were purchased.
 * @returns {number} The total cost.
 */
function calculateTotal(price, quantity) {
  return price * quantity;

```