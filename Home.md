Nix is developed in a (mostly) functional & test driven manner

The app consists in a series of React Functional Components that remain as self contained & independent as possible

[Algebraic data types](https://en.wikipedia.org/wiki/Algebraic_data_type), together with [type guards](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-guards-and-differentiating-types), are thoroughly used to implement most of the logic. Type definitions can be found at the Component.types.ts file

When possible, tests are written from the user perspective, disregarding implementation details, as recommended by [React Testing Library](https://testing-library.com/docs/react-testing-library/intro) guidelines. They can be found at Component.test.tsx

Thanks to a series of linters, together with prettier, we have tweaked TypeScript to ensure a nice functional syntax inspired by the likes of Elm or Kotlin. And yes, we are not using semicolons! Check our [Style Guide](https://github.com/minroud/nix/wiki/Style-Guide)