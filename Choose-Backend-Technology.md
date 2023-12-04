## Step 1: Install Node.js and npm

Ensure that you have Node.js and npm (Node Package Manager) installed on your machine. You can download them from the official website: [Node.js Downloads](https://nodejs.org/).

## Step 2: Install NestJS CLI

Open a terminal and install the NestJS CLI globally by running the following command:

```bash
npm install -g @nestjs/cli
```

## Step 3: Create a New NestJS Project

Use the NestJS CLI to create a new project. Choose an appropriate name for your project:

```bash
nest new your-project-name
```

Follow the prompts to select the package manager (npm or yarn) and the type of application you want to create. For your scenario, you might choose the default option (nestjs-starter).

## Step 4: Navigate to the Project Directory

Change your working directory to the newly created project:

```bash
cd your-project-name
```

## Step 5: Explore the Project Structure

NestJS follows a modular structure. Key directories include:

- `src`: Contains your application source code.
- `src/main.ts`: Entry point of your application.
- `src/app.module.ts`: Root module of your application.

## Step 6: Run the Development Server

To ensure everything is set up correctly, run the development server:

```bash
npm run start
```

This command will start the server, and you can access it at `http://localhost:3000` by default.

## Step 7: Optional - Install TypeScript for Better Development

NestJS uses TypeScript by default. If your text editor or IDE supports TypeScript, you'll benefit from better code completion and type checking.

## Step 8: Additional Configuration (Optional)

Explore the `nestjs-cli.json` file for additional configuration options. You can customize the project structure, enable/disable features, and more.
