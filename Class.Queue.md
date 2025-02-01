[**wiki-typedoc-example**](API Reference)

***

[API%20Reference](API Reference) / Queue

# Class: Queue\<T\>

Defined in: [queue.ts:3](https://github.com/dvorakjt/wiki-typedoc-example/blob/2e874cef63ed9217bd3b509635358a0c1c0bf867/src/queue.ts#L3)

## Type Parameters

• **T**

## Constructors

### new Queue()

> **new Queue**\<`T`\>(): [`Queue`](Class.Queue)\<`T`\>

#### Returns

[`Queue`](Class.Queue)\<`T`\>

## Methods

### enqueue()

> **enqueue**(`item`): `void`

Defined in: [queue.ts:11](https://github.com/dvorakjt/wiki-typedoc-example/blob/2e874cef63ed9217bd3b509635358a0c1c0bf867/src/queue.ts#L11)

Adds an item to the end of the queue.

#### Parameters

##### item

`T`

The item to be added.

#### Returns

`void`

***

### dequeue()

> **dequeue**(): `T`

Defined in: [queue.ts:20](https://github.com/dvorakjt/wiki-typedoc-example/blob/2e874cef63ed9217bd3b509635358a0c1c0bf867/src/queue.ts#L20)

Removes the first item in the queue and returns it.

#### Returns

`T`

Data of type `T`

***

### front()

> **front**(): `T`

Defined in: [queue.ts:38](https://github.com/dvorakjt/wiki-typedoc-example/blob/2e874cef63ed9217bd3b509635358a0c1c0bf867/src/queue.ts#L38)

Returns the first item in the queue but does not remove it.

#### Returns

`T`

Data of type `T`

***

### size()

> **size**(): `number`

Defined in: [queue.ts:56](https://github.com/dvorakjt/wiki-typedoc-example/blob/2e874cef63ed9217bd3b509635358a0c1c0bf867/src/queue.ts#L56)

Returns the number of items in the queue.

#### Returns

`number`

The length of the queue.

***

### isEmpty()

> **isEmpty**(): `boolean`

Defined in: [queue.ts:65](https://github.com/dvorakjt/wiki-typedoc-example/blob/2e874cef63ed9217bd3b509635358a0c1c0bf867/src/queue.ts#L65)

Returns true if the queue contains no items.

#### Returns

`boolean`

A boolean value indicating whether or not the queue is empty.
