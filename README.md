# portfolio

My personal site, set in a kitchen. Skills ride a conveyor belt as plates, and picking a project serves its tech stack onto a tray.

Built with React, TypeScript and Vite. No UI or animation libraries.

## Run

```sh
npm install
npm run dev
```

`npm run build` outputs a static site to `dist/`.

## Where things are

- `src/data/` all copy, links and lists
- `src/components/` sections, plates, conveyor
- `src/hooks/useConveyor.ts` the belt: arc layout, drag, momentum
- `src/hooks/useFlyIn.ts` plates flying from the belt to the tray and shelves
