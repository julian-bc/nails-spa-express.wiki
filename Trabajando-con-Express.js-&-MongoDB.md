# Introducción
Este es un tutorial básico paso a paso sobre cómo construir una API REST con Node.js, Express y MongoDB. La idea es tener un proyecto modular, mantenible y escalable.

<div align="center">
    <img witdh="560" height="480" alt="banner" src="https://github.com/user-attachments/assets/d2525fd6-415a-4d5e-820f-cf07e38b17cf" />
</div>

## Estructura de carpetas
La estructura más básica se compone con controladores, middlewares para manejo de errores, modelos, rutas, librerías y configuración centralizada.

``` lua
project/
│ .env
│ package.json
│ server.js
└─ src/
   ├─ config/
   │   └─ config.js
   ├─ controllers/
   │   └─ todo.controller.js
   ├─ libs/
   │   └─ db.js
   ├─ middlewares/
   │   └─ errorHandler.js
   ├─ models/
   │   └─ todo.model.js
   └─ routes/
       └─ todo.routes.js
```

## Variables de Entorno
Valores nombrados dinámicos en el que se ejecutan procesos y contienen información sobre archivos o configuraciones del sistema y otros datos relevantes.

``` env
PORT=4000
DB_USER=yourUser
DB_PASSWORD=yourPassword
DB_HOST=localhost
DB_PORT=27017
DB_NAME=todos_db
```

## Configuración
Un archivo de configuración centralizado puede ser muy util ya que facilita la gestión de la configuración, me permite como usuario y administrador modificar el funcionamiento de mi servidor sin la necesidad de modificar el código fuente.

``` config.js
import dotenv from "dotenv";
dotenv.config();

const {
  PORT,
  DB_USER,
  DB_PASSWORD,
  DB_HOST,
  DB_PORT,
  DB_NAME,
}= process.env

export default {
  port: PORT || 3000,
  databaseUrl: `mongodb://${DB_USER}:${DB_PASSWORD}@${DB_HOST}:${DB_PORT}/${DB_NAME}?authSource=admin` 
}
```

## Conexión a la base de datos
``` db.js
import mongoose from "mongoose";
import config from "../config/config.js";

export async function connectDB() {
  try {
    await mongoose.connect(config.databaseUrl);
    console.log("DB connected");
  } catch (error) {
    console.error(error);
    process.exit(1);
  }
}

```

## Modelo
Un modelo en mongoose es el puente entre código en Node.js y los documentos que viven en la base de datos MongoDB. Define la estructura, comportamiento y reglas de los datos que se van a emplear.

``` todo.model.js
import mongoose from "mongoose";

const todoSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      trim: true,
    },
    completed: {
      type: Boolean,
      default: false,
    },
  },
  { timestamps: true }
);

export default mongoose.model("Todo", todoSchema);
```

## Controlador
Son los encargados de exponer la API REST a unos endpoints en específico mediante la implementación de las routes posteriormente planteadas.

``` todo.controller.js
import Todo from "../models/todo.model.js";

export const getTodos = async (req, res, next) => {
  try {
    const todos = await Todo.find();
    res.json(todos);
  } catch (error) {
    next(error);
  }
};

export const getTodoById = async (req, res, next) => {
  try {
    const todo = await Todo.findById(req.params.id);
    if (!todo) return res.status(404).json({ message: "Todo not found" });
    res.json(todo);
  } catch (error) {
    next(error);
  }
};

export const createTodo = async (req, res, next) => {
  try {
    const newTodo = new Todo(req.body);
    await newTodo.save();
    res.status(201).json(newTodo);
  } catch (error) {
    next(error);
  }
};

export const updateTodo = async (req, res, next) => {
  try {
    const updated = await Todo.findByIdAndUpdate(req.params.id, req.body, {
      new: true,
    });
    if (!updated) return res.status(404).json({ message: "Todo not found" });
    res.json(updated);
  } catch (error) {
    next(error);
  }
};

export const deleteTodo = async (req, res, next) => {
  try {
    const deleted = await Todo.findByIdAndDelete(req.params.id);
    if (!deleted) return res.status(404).json({ message: "Todo not found" });
    res.json({ message: "Todo deleted successfully" });
  } catch (error) {
    next(error);
  }
};
```

## Sobre los Middlewares
Funciones que se ejecutan antes de la lógica con el propósito de procesar información a rutas protegidas. Permite la anticipación y realización de cambios de funcionamiento de la aplicación, en resumida cuentas un middleware es código que procesa la información de peticiones provenientes antes de su acoplamiento al flujo principal de la aplicación.

``` errorHandler.js
export const errorHandler = (err, req, res, next) => {
  console.error("Error:", err.message);
  res.status(500).json({
    success: false,
    message: err.message || "Internal server error",
  });
};
```

## Rutas
Las rutas son funciones que manejan solicitudes HTTP. Cuando el cliente realiza una petición el enrutador identifica la URL solicitada y dirige dicha solicitud al controlador correspondiente.

``` todo.routes.js
import { Router } from "express";
import {
  getTodos,
  getTodoById,
  createTodo,
  updateTodo,
  deleteTodo,
} from "../controllers/todo.controller.js";

const router = Router();

router.get("/", getTodos);
router.get("/:id", getTodoById);
router.post("/", createTodo);
router.put("/:id", updateTodo);
router.delete("/:id", deleteTodo);

export default router;
```

## Index.js / Server.js
Servidor principal en donde se implementa todo lo anteriormente mencionado.

``` server.js
import express from "express";
import config from "./src/config/config.js";
import morgan from "morgan";
import { connectDB } from "./src/libs/db.js";
import todoRouter from "./src/routes/todo.routes.js";
import { errorHandler } from "./src/middlewares/errorHandler.js";

const app = express();

// Middlewares
app.use(express.json());
app.use(morgan("dev"));

// Routes
app.use("/api/v1/todos", todoRouter);

// Error handler
app.use(errorHandler);

// Connect DB & start server
connectDB().then(() => {
  app.listen(config.port, () => {
    console.log(`Server is running on http://localhost:${config.port}`);
  });
});
```