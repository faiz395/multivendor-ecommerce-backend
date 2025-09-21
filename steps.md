1. Create PRD
2. Initialize the backend
3. Install Pritter as dev dependency and formatting, pritteir ignore file and pritteir format command
4. Install nodemon as dev dependency and setup npm run dev command
5. Setup env file by installing dotenv package
6. Project Resturcturing add (1. public folder for images, etc., 2. src -> (folders inside src 1. controllers, 2. db, 3. middlewares, 4. models, 5. routes, 6. utils, 7. validators and move index.js into src folder))
7. Install express
8. Setup Postman save variables etc.
9. create a seperate app.js for express and import app from app.js to index.js this is done to make sure index.js is independant of express and follows best practices
10. setup express middlewares using app.use() in app.js eg: express.json(), express.urlencoded(), express.static()
11. setup cors using app.use() and in that set (1. origin, credentials, methods, allowedHeaders), here is the code snippet "
    // basic middleware configuratin
    app.use(express.json({ limit: "16kb" }));
    app.use(express.urlencoded({ extended: true, limit: "16kb" }));
    app.use(express.static("public"));

// cors configuration(app.use(
app.use(
cors({
origin: process.env.CORS_ORIGIN?.split(",") || "http://localhost:5173",
credentials: true, // allow cookies etc.
methods: ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
allowedHeaders: ["Authorization", "Content-Type"],
}),
);
" 12. standardize the response and erros (in utils folder create a api-response.js, class ApiResponse {} in that create a constructor and standardie the response by exporting that class, here is the code snippet "class ApiResponse {
constructor(statusCode, data, message = "Success") {
this.statusCode = statusCode;
this.data = data;
this.message = message;
this.success = statusCode < 400;
}
}

export { ApiResponse };
", for erros standardization create a file api-error.js with this code snippet "
class ApiError extends Error {
constructor(
statusCode,
message = "Something Went Wrong",
errors = [],
stack = "",
) {
super(message);
this.statusCode = statusCode;
this.data = null;
this.message = message;
this.success = false;
this.errors = errors;

    if (stack) {
      this.stack = stack;
    } else {
      Error.captureStackTrace(this, this.constructor);
    }

}
}

export { ApiError };

")

13. create a constants file in utils folder and create constants that you might need in the project
14. create mongodb connection, in db folder create index.js, install mongoose and the add this code snippet "import mongoose from "mongoose";

const connectDB = async() => {
try {
await mongoose.connect(process.env.MONGO_URI)
console.log("MongoDB connected")
} catch (error) {
console.error("MongoDB connection error", error);
process.exit(1)
}
}

export default connectDB;"
