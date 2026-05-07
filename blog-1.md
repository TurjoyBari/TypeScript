# Why `any` is Called a Type Safety Hole and Why `unknown` is Safer

## Introduction

TypeScript is designed to make JavaScript development safer by adding static typing. However, the `any` type can completely disable these safety features. Because of this, developers often describe `any` as a “type safety hole.”

A safer alternative is `unknown`, which allows developers to work with unpredictable data while still maintaining type safety through a concept called type narrowing.

---

## Why `any` is Dangerous

When a variable is declared as `any`, TypeScript stops checking its type.

```ts
let value: any = "Hello";

value.toFixed(2);