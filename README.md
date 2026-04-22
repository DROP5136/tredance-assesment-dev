# Workflow Designer (React Flow)

## Overview

This project is a visual workflow designer built with React Flow. It allows users to create and connect nodes on a canvas to simulate how a workflow works.

The goal of this project was to explore frontend architecture, state management, and handling graph-based data in a clean and scalable way.

---

## Features

- Create different types of nodes (Task, Approval, End)
- Drag and reposition nodes on the canvas
- Connect nodes to define workflow flow
- Click on nodes to edit their properties
- Real-time label updates
- Basic workflow simulation (logs nodes and edges)
- Simple and responsive UI

---

## Tech Stack

- React – UI development
- React Flow – Graph visualization and interaction
- JavaScript (ES6) – Logic and state handling
- Vite – Development server and build tool

---

## How to Run the Project

1. Install dependencies:

    npm install

2. Start the development server:

    npm run dev

3. Open in browser:

    http://localhost:5173/

---

## Project Structure

workflow-designer/
│
├── src/
│   ├── Canvas.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── App.css
│
├── public/
├── package.json
└── README.md

---

## Architecture

This application follows a state-driven architecture using React and React Flow.

### Core Idea

The workflow is represented as a graph:

- Nodes → Workflow steps
- Edges → Connections between steps

---

### State Management

The app uses React Flow hooks:

- useNodesState → manages nodes (position, updates, drag)
- useEdgesState → manages connections
- useState → tracks the selected node for editing

---

### Data Flow

User Action → State Update → React Re-render → UI Update

Example:
- User clicks "Add Node"
- Node is added to state
- React re-renders
- Node appears on canvas

---

### Key Functionalities

#### Node Creation
Adds new nodes dynamically with random positions.

#### Edge Connection
Handles linking nodes using React Flow’s addEdge.

#### Node Editing
- Clicking a node stores it in state
- Edit panel updates the node label in real time

#### Workflow Simulation
- Converts nodes and edges into structured data
- Logs output for inspection

---

### Component Responsibilities

#### Canvas.jsx
- Handles core logic (nodes, edges, interactions)
- Manages workflow state
- Processes all user actions

#### App.jsx
- Wrapper component that renders the canvas

---

## What I Focused On

- Keeping the implementation clean and functional
- Proper state management using hooks
- Real-time interactivity
- Building a working prototype rather than focusing too much on UI

---

## Future Improvements

- Workflow validation (Start → End enforcement)
- Export/Import workflow as JSON
- Backend integration for saving workflows
- Advanced node configurations (forms per node type)
- Improved UI/UX design

---

## Author

Lakshay Batra