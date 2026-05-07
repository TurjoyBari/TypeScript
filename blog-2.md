
---

## `blog-2.md`

````md
# How Generics Build Reusable and Strongly Typed Code in TypeScript

## Introduction

Generics are one of the most powerful features in TypeScript. They allow developers to create reusable functions, interfaces, and components without losing type safety.

Instead of writing separate logic for different data types, generics make it possible to write one flexible solution that works everywhere.

---

## The Problem Without Generics

Without generics, developers often repeat similar code.

```ts
function getString(value: string): string {
  return value;
}

function getNumber(value: number): number {
  return value;
}