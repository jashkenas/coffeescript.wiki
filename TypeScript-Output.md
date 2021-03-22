> This is a living document to assemble product requirements for potential TypeScript output from the CoffeeScript compiler.

If the CoffeeScript compiler were to *output* TypeScript source code, similar to the way it outputs [JSX](https://coffeescript.org/#breaking-changes-jsx-and-the-less-than-and-greater-than-operators) now, what TypeScript syntax should it support?

It’s a separate question what CoffeeScript syntax will be designed to support each TypeScript syntax; for now we just want to create a list of output syntax that we eventually want to support.

### [Type Annotations](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html#type-annotations)

```ts
function greeter(person: string) {}

class Student {
  fullName: string;
  constructor(public firstName: string, public middleInitial: string, public lastName: string) {}
}

let list: Array<number> = [1, 2, 3];
```

### [Type Assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)

```ts
const myCanvas = document.getElementById("main_canvas") as HTMLCanvasElement;
const myCanvas = <HTMLCanvasElement>document.getElementById("main_canvas");
```

### [Nonnull assertion](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#non-null-assertion-operator-postfix-)
```ts
function liveDangerously(x?: number | undefined) {
  // No error
  console.log(x!.toFixed());
}
```

### [Type Predicates](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates)

```ts
function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}
```

### [Generic Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html#generic-functions)

```ts
function firstElement<Type>(arr: Type[]): Type {
  return arr[0];
}
```

### [Function Overloads](https://www.typescriptlang.org/docs/handbook/2/functions.html#function-overloads)

```ts
function makeDate(timestamp: number): Date;
function makeDate(m: number, d: number, y: number): Date;
function makeDate(mOrTimestamp: number, d?: number, y?: number): Date {
  if (d !== undefined && y !== undefined) {
    return new Date(y, mOrTimestamp, d);
  } else {
    return new Date(mOrTimestamp);
  }
}
const d1 = makeDate(12345678);
const d2 = makeDate(5, 5, 5);
```

### [Interfaces](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html#interfaces)

```ts
interface Person {
  firstName: string;
  lastName: string;
}
```

### [Composing Types](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html#composing-types)

```ts
type WindowStates = "open" | "closed" | "minimized";
type BotId = string | number
```

### [Enum](https://www.typescriptlang.org/docs/handbook/enums.html)
```ts
enum BooleanLikeHeterogeneousEnum {
  No = 0,
  Yes = "YES",
}
```

### [Optional Parameters](https://www.typescriptlang.org/docs/handbook/functions.html#optional-and-default-parameters)
```ts
function buildName(firstName: string, lastName?: string) {
  if (lastName) return firstName + " " + lastName;
  else return firstName;
}
```

### [Public, private, and protected modifiers](https://www.typescriptlang.org/docs/handbook/classes.html#public-private-and-protected-modifiers)
```ts
class Animal {
  private id: string;
  protected name: string;
  public constructor(theName: string) {
    this.name = theName;
  }
  public move(distanceInMeters: number) {
    console.log(`${this.name} moved ${distanceInMeters}m.`);
  }
}
```

### [Readonly modifier](https://www.typescriptlang.org/docs/handbook/classes.html#readonly-modifier)
```ts
class Octopus {
  readonly name: string;
  readonly numberOfLegs: number = 8;
  constructor(theName: string) {
    this.name = theName;
  }
}
```

### [Accessors](https://www.typescriptlang.org/docs/handbook/classes.html#accessors) (ES6)
```ts
class Employee {
  private _fullName: string;

  get fullName(): string {
    return this._fullName;
  }

  set fullName(newName: string) {
    if (newName && newName.length > fullNameMaxLength) {
      throw new Error("fullName has a max length of " + fullNameMaxLength);
    }
    this._fullName = newName;
  }
}
```

### [Abstract Classes](https://www.typescriptlang.org/docs/handbook/classes.html#abstract-classes)
```ts
abstract class Animal {
  abstract makeSound(): void;
  move(): void {
    console.log("roaming the earth...");
  }
}

class Cat extends Animal {
  constructor() {
    super("I'm a cat"); // constructors in derived classes must call super()
  }
  makeSound(): void {
    console.log('Meowwww')
  }
}
```

### [Declaration](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#global-augmentation)
```ts
declare global {
  interface Array<T> {
    toObservable(): Observable<T>;
  }
}

Array.prototype.toObservable = function() {
  ...
};
```