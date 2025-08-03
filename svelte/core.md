# Svelte 5

## .svelte files

Components are written in `.svelte` files using a superset of HTML. All sections are optional.

```svelte
<script module>
	// module-level logic (rarely used)
</script>

<script>
	// instance-level logic
</script>

<style>
	/* scoped styles */
</style>
```

## `<script>`

Contains JavaScript that runs when component instance is created. Top-level variables can be referenced in markup.
Use runes for component props and reactivity.

## `<script module>`

Runs once when module first evaluates, not per component instance. Variables accessible elsewhere in component.

```svelte
<script module>
	let total = 0;
</script>

<script>
	total += 1;
	console.log(`instantiated ${total} times`);
</script>
```

## `<style>`

CSS scoped to component only.

```svelte
<style>
	p {
		/* only affects <p> elements in this component */
		color: burlywood;
	}
</style>
```

# Runes

Runes are symbols with `$` prefix that control the Svelte compiler. They're keywords, not functions.

```js
let message = $state('hello');
```

- No import needed - they're globals
- Not values - can't assign to variables or pass as arguments  
- Only valid in specific positions (compiler enforces this)

## $state

Creates reactive state that triggers UI updates when changed.

```svelte
<script>
	let count = $state(0);
</script>

<button onclick={() => count++}>
	clicks: {count}
</button>
```

State values are plain JavaScript - no special API needed for updates.

### Deep state

Arrays and objects become deeply reactive proxies:

```js
let todos = $state([
	{
		done: false,
		text: 'add more todos'
	}
]);
```

Granular updates work:
```js
todos[0].done = !todos[0].done; // triggers updates
todos.push({ done: false, text: 'eat lunch' }); // also reactive
```

**Gotcha:** Destructuring breaks reactivity:
```js
let { done, text } = todos[0];
// `done` won't update when todos[0].done changes
```


### $state.raw

Non-reactive state - can only be reassigned, not mutated:

```js
let person = $state.raw({
	name: 'Heraclitus',
	age: 49
});

person.age += 1; // no effect
person = { name: 'Heraclitus', age: 50 }; // works
```

Better performance for large objects you won't mutate.

### $state.snapshot

Get static snapshot of reactive state:

```svelte
<script>
	let counter = $state({ count: 0 });

	function onclick() {
		console.log($state.snapshot(counter)); // logs object, not proxy
	}
</script>
```

Useful for external libraries that don't expect proxies.

### Sharing state across modules

state must not be shared outside of the module
## $derived

Derived state is declared with the `$derived` rune:

```svelte
<script>
	let count = $state(0);
	let doubled = $derived(count * 2);
</script>

<button onclick={() => count++}>
	{doubled}
</button>

<p>{count} doubled is {doubled}</p>
```

The expression inside `$derived(...)` should be free of side-effects. Svelte will disallow state changes (e.g. `count++`) inside derived expressions.

Code in Svelte components is only executed once at creation. Without the `$derived` rune, `doubled` would maintain its original value even when `count` changes.

### `$derived.by`

For complex derivations that don't fit inside a short expression, use `$derived.by` which accepts a function:

```svelte
<script>
	let numbers = $state([1, 2, 3]);
	let total = $derived.by(() => {
		let total = 0;
		for (const n of numbers) {
			total += n;
		}
		return total;
	});
</script>

<button onclick={() => numbers.push(numbers.length + 1)}>
	{numbers.join(' + ')} = {total}
</button>
```

`$derived(expression)` is equivalent to `$derived.by(() => expression)`.

### Dependencies

Anything read synchronously inside the `$derived` expression is considered a dependency. When state changes, the derived is marked as dirty and recalculated when next read.

To exempt state from being a dependency, use `untrack`.

### Overriding derived values

You can temporarily override derived values by reassigning them (when declared with `let`). Useful for optimistic UI.

## $effect

Effects run when state updates

**Don't update state inside effects** - leads to infinite loops. Use alternatives below.
**Don't  use for sync state** - use $derived instead

Effects run after mount in microtasks. Can return teardown function:

```svelte
<script>
	let count = $state(0);
	let milliseconds = $state(1000);

	$effect(() => {
		// This will be recreated whenever `milliseconds` changes
		const interval = setInterval(() => {
			count += 1;
		}, milliseconds);

		return () => {
			// if a teardown function is provided, it will run
			// a) immediately before the effect re-runs
			// b) when the component is destroyed
			clearInterval(interval);
		};
	});
</script>

<h1>{count}</h1>

<button onclick={() => (milliseconds *= 2)}>slower</button>
<button onclick={() => (milliseconds /= 2)}>faster</button>
```

### Dependencies

Anything read synchronously inside the `$state` expression is considered a dependency. When state changes, the effect is rerun.

To exempt state from being a dependency, use `untrack`.

**Object vs property tracking:**

```svelte
<script>
	let state = $state({ value: 0 });
	let derived = $derived({ value: state.value * 2 });

	// this will run once, because `state` is never reassigned (only mutated)
	$effect(() => {
		state;
	});

	// this will run whenever `state.value` changes...
	$effect(() => {
		state.value;
	});

	// ...and so will this, because `derived` is a new object each time
	$effect(() => {
		derived;
	});
</script>

<button onclick={() => (state.value += 1)}>
	{state.value}
</button>

<p>{state.value} doubled is {derived.value}</p>
```

**Conditional dependencies:** Only tracks values read in last run.

### $effect.pre

Runs **before** DOM updates:

```js
	$effect.pre(() => {
		// do something before update
	});
```


## $props

Pass props to components like attributes:

```svelte
<!file: App.svelte>
<script>
	import MyComponent from './MyComponent.svelte';
</script>

<MyComponent adjective="cool" />
```

Receive props with `$props` rune:

```svelte
<!file: MyComponent.svelte>
<script>
	let props = $props();
</script>

<p>this component is {props.adjective}</p>
```

More commonly, destructure props:

```svelte
<!file: MyComponent.svelte>
<script>
	let{ adjective }= $props();
</script>

<p>this component is {adjective}</p>
```

### Fallback values

```js
let { adjective = 'happy' } = $props();
```

### Rest props

```js
let { a, b, c, ...others } = $props();
```

### Updating props

Props update when parent changes. Child can temporarily override prop values:

```svelte
<!file: App.svelte>
<script>
	import Child from './Child.svelte';

	let count = $state(0);
</script>

<button onclick={() => (count += 1)}>
	clicks (parent): {count}
</button>

<Child {count} />
```

```svelte
<!file: Child.svelte>
<script>
	let { count } = $props();
</script>

<button onclick={() => (count += 1)}>
	clicks (child): {count}
</button>
```

# Basic markup

Markup inside Svelte components is HTML++.

## Tags

- Lowercase tags (`<div>`) = HTML elements
- Capitalized/dot notation (`<Widget>`, `<my.stuff>`) = components

```svelte
<script>
	import Widget from './Widget.svelte';
</script>

<div>
	<Widget />
</div>
```

## Element attributes

Work like HTML. Values can contain or be JavaScript expressions:

```svelte
<div class="foo">
	<button disabled>can't touch this</button>
</div>
```

```svelte
<a href="page/{p}">page {p}</a>
```

```svelte
<button disabled={!clickable}>...</button>
```

**Attribute rules:**
- Boolean attributes: included if truthy, excluded if falsy
- Other attributes: included unless nullish (`null`/`undefined`)
- Shorthand: `{name}` instead of `name={name}`

```svelte
<input required={false} placeholder="This input field is not required" />
<div title={null}>This div has no title attribute</div>
```

```svelte
<button {disabled}>...</button>
```

## Component props

Same rules as attributes

```svelte
<Widget foo={bar} answer={42} text="hello" />
```

## Spread attributes

Pass multiple attributes at once. Order matters:

```svelte
<Widget a="b" {...things} c="d" />
```

## Events

Use `on` prefix, lowercase

```svelte
<button onclick={() => console.log('clicked')}>click me</button>
```

Event attributes support:
- Shorthand: `<button {onclick}>click me</button>`
- Spreading: `<button {...eventAttrs}>click me</button>`

**Event delegation:**  most common html events are delegated, so
- Avoid `stopPropagation` with `addEventListener`
- Use `on` from `svelte/events` instead of `addEventListener`

## Text expressions

JavaScript expressions in curly braces. `null`/`undefined` omitted, others stringified:

```svelte
<h1>Hello {name}!</h1>
```

Render HTML (dangerous):

```svelte
{@html potentiallyUnsafeHtmlString}
```

## Comments

HTML comments work. Use `svelte-ignore` to disable warnings:


## {#if ...}

Conditionally render content using if blocks.

### Syntax

```svelte
{#if expression}...{/if}
{#if expression}...{:else if expression}...{/if}
{#if expression}...{:else}...{/if}
```

## {#each ...}

### Basic syntax

```svelte
{#each expression as name}...{/each}
{#each expression as name, index}...{/each}
```

Works with arrays, array-like objects (with `length` property), or iterables like `Map` and `Set`.

### Keyed each blocks

```svelte
{#each expression as name (key)}...{/each}
{#each expression as name, index (key)}...{/each}
```

Keys enable intelligent updates (insert/move/delete) instead of updating all items. Use strings/numbers for persistent identity.

```svelte
{#each items as item (item.id)}
	<li>{item.name} x {item.qty}</li>
{/each}
```

### Destructuring

```svelte
{#each items as { id, name, qty }, i (id)}
	<li>{i + 1}: {name} x {qty}</li>
{/each}
```

### Else blocks

```svelte
{#each expression as name}...{:else}...{/each}
```

Renders when list is empty:

```svelte
{#each todos as todo}
	<p>{todo.text}</p>
{:else}
	<p>No tasks today!</p>
{/each}
```

## {#key ...}

```svelte
{#key expression}...{/key}
```

Destroys and recreates contents when expression changes.

**Component reinstantiation:**
```svelte
{#key value}
	<Component />
{/key}
```

**Trigger transitions on value change:**
```svelte
{#key value}
	<div transition:fade>{value}</div>
{/key}
```

## {#await ...}

Await blocks handle Promise states: pending, fulfilled, rejected.

### Syntax

```svelte
{#await expression}...{:then name}...{:catch name}...{/await}
{#await expression}...{:then name}...{/await}
{#await expression then name}...{/await}
{#await expression catch name}...{/await}
```

### Basic Usage

```svelte
{#await promise}
	<p>waiting for the promise to resolve...</p>
{:then value}
	<p>The value is {value}</p>
{:catch error}
	<p>Something went wrong: {error.message}</p>
{/await}
```

### Lazy Component Loading

```svelte
{#await import('./Component.svelte') then { default: Component }}
	<Component />
{/await}
```

## {#snippet ...}

Create reusable chunks of markup inside components.

### Syntax

```svelte
{#snippet name()}...{/snippet}
```

```svelte
{#snippet name(param1, param2, paramN)}...{/snippet}
```

### Basic Usage

Instead of duplicating markup use snippets:

```svelte
{#snippet figure(image)}
	<figure>
		<img src={image.src} alt={image.caption} width={image.width} height={image.height} />
		<figcaption>{image.caption}</figcaption>
	</figure>
{/snippet}

{#each images as image}
	{#if image.href}
		<a href={image.href}>
			{@render figure(image)}
		</a>
	{:else}
		{@render figure(image)}
	{/if}
{/each}
```

Snippets can reference themselves and each other:

```svelte
{#snippet blastoff()}
	<span>🚀</span>
{/snippet}

{#snippet countdown(n)}
	{#if n > 0}
		<span>{n}...</span>
		{@render countdown(n - 1)}
	{:else}
		{@render blastoff()}
	{/if}
{/snippet}

{@render countdown(10)}
```

### Passing Snippets to Components

#### Explicit Props

```svelte
<script>
	import Table from './Table.svelte';
</script>

{#snippet header()}
	<th>fruit</th>
{/snippet}

<Table {header} />
```

#### Implicit Props

Snippets declared inside a component become props:

```svelte
<Table>
	{#snippet header()}
		<th>fruit</th>
	{/snippet}
</Table>
```

#### Implicit `children` Snippet

Content inside component tags becomes the `children` snippet:

```svelte
<!file: App.svelte>
<Button>click me</Button>
```

```svelte
<!file: Button.svelte>
<script>
	let { children } = $props();
</script>

<button>{@render children()}</button>
```

#### Optional Snippets

Use optional chaining:

```svelte
<script>
    let { children } = $props();
</script>

{@render children?.()}
```

Or `#if` with fallback:

```svelte
<script>
    let { children } = $props();
</script>

{#if children}
    {@render children()}
{:else}
    fallback content
{/if}
```

### Notes

- Parameters can have default values and be destructured
- No rest parameters allowed

## {@render ...}

Render [snippets](snippet) using `{@render ...}` tags.

```svelte
{#snippet sum(a, b)}
	<p>{a} + {b} = {a + b}</p>
{/snippet}

{@render sum(1, 2)}
{@render sum(3, 4)}
{@render sum(5, 6)}
```

Expression can be identifier or JavaScript expression:

```svelte
{@render (cool ? coolSnippet : lameSnippet)()}
```
## {@html ...}

Inject raw HTML into components:

```svelte
<article>
	{@html content}
</article>
```

### Styling

`{@html}` content is invisible to Svelte scoped styles. Use `:global` modifier:

```svelte
<style>
	article :global(a) { color: hotpink }
	article :global(img) { width: 100% }
</style>
```

## {@attach ...}

Attachments are functions that run when an element mounts or when state updates. They can return a cleanup function.

```svelte
<script>
	function myAttachment(element) {
		console.log(element.nodeName); // 'DIV'

		return () => {
			console.log('cleaning up');
		};
	}
</script>

<div {@attach myAttachment}>...</div>
```

### Attachment factories

Functions can return attachments for reusability:

```svelte
<script>
	import tippy from 'tippy.js';
	let content = $state('Hello!');

	function tooltip(content) {
		return (element) => {
			const tooltip = tippy(element, { content });
			return tooltip.destroy;
		};
	}
</script>

<input bind:value={content} />

<button {@attach tooltip(content)}>
	Hover me
</button>
```

Attachments recreate when dependencies change.

### Inline attachments

```svelte
<canvas
	width={32}
	height={32}
	{@attach (canvas) => {
		const context = canvas.getContext('2d');

		$effect(() => {
			context.fillStyle = color;
			context.fillRect(0, 0, canvas.width, canvas.height);
		});
	}}
></canvas>
```

### Component attachments

Attachments on components become props that spread to elements:

```svelte
<!file: Button.svelte>
<script>
	let { children, ...props } = $props();
</script>

<button {...props}>
	{@render children?.()}
</button>
```

```svelte
<!file: App.svelte>
<Button {@attach tooltip(content)}>
	Hover me
</Button>
```

### Controlling re-runs

Attachments are fully reactive. To prevent expensive re-runs, use inner $effect ( only $effect will rerun )

```js
function foo(getBar) {
	return (node) => {
		veryExpensiveSetupWork(node);

		$effect(() => {
			update(node, getBar());
		});
	}
}
```

## {@const ...}

The `{@const ...}` tag defines a local constant within blocks.

```svelte
{#each boxes as box}
	{@const area = box.width * box.height}
	{box.width} * {box.height} = {area}
{/each}
```

**Usage**: Only allowed as immediate child of blocks (`{#if}`, `{#each}`, `{#snippet}`), components (`<Component />`), or `<svelte:boundary>`.





## style:

The `style:` directive provides shorthand for setting multiple styles on an element.

### Basic Usage

```svelte
<div style:color="red">...</div>
<div style="color: red;">...</div>
```

### Dynamic Values

```svelte
<div style:color={myColor}>...</div>
```

### Shorthand Form

```svelte
<div style:color>...</div>
```

### Multiple Styles

```svelte
<div style:color style:width="12rem" style:background-color={darkMode ? 'black' : 'white'}>...</div>
```

### Important Modifier

```svelte
<div style:color|important="red">...</div>
```

### Precedence

`style:` directives take precedence over `style` attributes:

```svelte
<div style="color: blue;" style:color="red">This will be red</div>
```

## class

Two ways to set classes: `class` attribute and `class:` directive.

### Attributes

Basic usage:
```svelte
<div class={large ? 'large' : 'small'}>...</div>
```

> Falsy values stringify (`class="false"`), except `undefined`/`null` which omit the attribute.

### Objects and arrays

`class` accepts objects/arrays

**Objects** - truthy keys are added:
```svelte
<script>
	let { cool } = $props();
</script>

<div class={{ cool, lame: !cool }}>...</div>
```

**Arrays** - truthy values combined:
```svelte
<div class={[faded && 'saturate-0 opacity-50', large && 'scale-200']}>...</div>
```

**Nested arrays/objects** can be used
# Styles

## Scoped styles

Svelte components include `<style>` elements with CSS scoped by default using hashed classes (e.g. `svelte-123xyz`).

```svelte
<style>
	p {
		/* this will only affect <p> elements in this component */
		color: burlywood;
	}
</style>
```

## Global styles

### :global(...)

Apply styles to a single selector globally:

```svelte
<style>
	div :global(strong) {
		/* applies to all <strong> elements, in any component,
		   that are inside <div> elements belonging
		   to this component */
		color: goldenrod;
	}

	p:global(.big.red) {
		/* applies to all <p> elements belonging to this component
		   with `class="big red"`, even if it is applied
		   programmatically (for example by a library) */
	}
</style>
```

### :global

Apply styles to multiple selectors globally using blocks:

```svelte
<style>
	:global {
		/* applies to every <div> in your application */
		div { ... }

		/* applies to every <p> in your application */
		p { ... }
	}

	.a :global {
		/* applies to every `.b .c .d` element, in any component,
		   that is inside an `.a` element in this component */
		.b .c .d {...}
	}
</style>
```

## Custom Properties

Pass CSS custom properties (static and dynamic) to components:

```svelte
<Slider
	bind:value
	min={0}
	max={100}
	--track-color="black"
	--thumb-color="rgb({r} {g} {b})"
/>
```

This desugars to a wrapper element:

```svelte
<svelte-css-wrapper style="display: contents; --track-color: black; --thumb-color: rgb({r} {g} {b})">
	<Slider
		bind:value
		min={0}
		max={100}
	/>
</svelte-css-wrapper>
```

For SVG elements, uses `<g>`



# Error handling

```svelte
<svelte:boundary onerror={handler}>...</svelte:boundary>
```

Guards against errors in part of your app from breaking the whole app. Catches errors during rendering/updating children and `$effect` functions.

**Does NOT catch**: Event handlers, `setTimeout`, async work outside rendering.

## Properties

### `failed`

Renders when error occurs. Receives `error` and `reset` function:

```svelte
<svelte:boundary>
	<FlakyComponent />

	{#snippet failed(error, reset)}
		<button onclick={reset}>oops! try again</button>
	{/snippet}
</svelte:boundary>
```

Can be passed explicitly: `<svelte:boundary {failed}>...</svelte:boundary>`

### `onerror`

Called with `error` and `reset` arguments. Useful for error reporting:

```svelte
<svelte:boundary onerror={(e) => report(e)}>
	...
</svelte:boundary>
```



# Context

Context allows components to access values from parent components without prop-drilling.

## Basic Usage

Parent sets context with `setContext(key, value)`:

```svelte
<!file: Parent.svelte>
<script>
	import { setContext } from 'svelte';

	setContext('my-context', 'hello from Parent.svelte');
</script>
```

Child retrieves with `getContext`:

```svelte
<!file: Child.svelte>
<script>
	import { getContext } from 'svelte';

	const message = getContext('my-context');
</script>

<h1>{message}, inside Child.svelte</h1>
```

Available functions: `setContext`, `getContext`, `hasContext`, `getAllContexts`.

# Lifecycle hooks

## `onMount`

Runs after component mounts to DOM. Must be called during component initialization. Doesn't run on server.

```svelte
<script>
	import { onMount } from 'svelte';

	onMount(() => {
		console.log('the component has mounted');
	});
</script>
```

Return function for cleanup on unmount:

```svelte
<script>
	import { onMount } from 'svelte';

	onMount(() => {
		const interval = setInterval(() => {
			console.log('beep');
		}, 1000);

		return () => clearInterval(interval);
	});
</script>
```

## `onDestroy`

Runs before component unmounts

```svelte
<script>
	import { onDestroy } from 'svelte';

	onDestroy(() => {
		console.log('the component is being destroyed');
	});
</script>
```

## `tick`

Promise that resolves after pending state changes apply. Use instead of "after update" hook.

```svelte
<script>
	import { tick } from 'svelte';

	$effect.pre(() => {
		console.log('the component is about to update');
		tick().then(() => {
				console.log('the component just updated');
		});
	});
</script>
```

# Imperative component API

Functions for creating and managing Svelte components imperatively.

## `mount`

Creates and mounts a component to a DOM element:

```js
// @errors: 2322
import { mount } from 'svelte';
import App from './App.svelte';

const app = mount(App, {
	target: document.querySelector('#app'),
	props: { some: 'property' }
});
```

**Note:** Effects (including `onMount` callbacks) don't run during `mount`. Use `flushSync()` to force pending effects to run.

## `unmount`

Removes a mounted component:

```js
import { mount, unmount } from 'svelte';
import App from './App.svelte';

const app = mount(App, { target: document.body });

// later
unmount(app, { outro: true });
```

Returns a `Promise` if `options.outro` is true (waits for transitions).


# instructions for LLMs: 

Always use Svelte 5 runes and Svelte 5 syntax. Runes do not need to be imported, they are globals. $state() runes are always declared using `let`, never with `const`. When passing a function to $derived, you must always use $derived.by(() => ...). Error boundaries can only catch errors during component rendering and at the top level of an $effect inside the error boundary. Error boundaries do not catch errors in onclick or other event handlers.