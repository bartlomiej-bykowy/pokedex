# 🧢 Pokedex CLI App

A simple interactive Pokedex application written in **Node.js** and **TypeScript**.  
Explore the Pokemon world, catch your favorites, and build your own Pokedex — all from the terminal!

---

## 🚀 Getting Started

This project uses **pnpm** by default, but you're free to use `npm`, `yarn`, or any other Node-compatible package manager.

### 📦 Install dependencies

```bash
pnpm install
# or
npm install
# or
yarn install
```

### 📦 Install dependencies

```bash
pnpm start
# or
npm run start
# or
yarn start
```

## 🕹 Available Commands

`catch [pokemon_name]`:

```bash
catch pikachu
```

Attempts to catch a Pokemon by name (e.g. catch pikachu).
If successful, the Pokemon is added to your Pokedex.

`explore [location_area]`:

```bash
explore canalave-city-area
```

Explores a location area and lists the Pokemon that can be found there.

`inspect [pokemon_name]`:

```bash
inspect pikachu
```

It takes the name of a Pokemon and prints the name, height, weight, stats and type(s) of the Pokemon.

`map`:

```bash
map
```

Lists 20 Pokemon location areas from the Pokemon world.
Each subsequent call displays the next 20.

`mapb`:

```bash
mapb
```

Lists 20 Pokemon location areas from the Pokemon world.
Each subsequent call displays the previous 20.

`pokedex`:

```bash
pokedex
```

Prints a list of all Pokemon you’ve caught.

`help`:

```bash
help
```

Displays the help screen with available commands.

`exit`:

```bash
exit
```

Closes the application.

## 📎 Notes

- Make sure you have an active internet connection — the app fetches data from the [PokeAPI](https://pokeapi.co/).
- Names passed to commands should match the API format (e.g. canalave-city-area, not Canalave City).
