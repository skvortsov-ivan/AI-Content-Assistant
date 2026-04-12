# AI Content Assistant

This repository contains two ASP.NET Core Web API projects that work together. Service A is the public-facing API that receives prompts, stores generated content, and exposes CRUD endpoints. Service B is an internal LLM proxy that communicates with the chosen Large Language Model (such as Ollama or OpenAI) and returns generated text to Service A. Both services must run at the same time for the system to function.

## How to run both projects locally:

Open the solution in Visual Studio or VS Code. Make sure both ServiceA and ServiceB are visible in the solution. In Visual Studio, right‑click the solution, choose “Set Startup Projects…”, select “Multiple startup projects”, and set both ServiceA and ServiceB to “Start”. In VS Code, open two terminals and run “dotnet run” inside each project folder. Service A usually runs on https://localhost:7268 and Service B on https://localhost:7013. You can open Scalar for Service A at https://localhost:5001/scalar/v1.

## Setting up User Secrets (required):

Both services use User Secrets so that no API keys are stored in the repository. Navigate to the ServiceB project folder and run “dotnet user-secrets init”. Then set your LLM API key using “dotnet user-secrets set "Llm:ApiKey" "YOUR_API_KEY"”. Also set the base URL for your LLM provider, for example “dotnet user-secrets set "Llm:BaseUrl" "https://api.openai.com/v1/"”. If you use Ollama locally, set the base URL to “http://localhost:11434/api/”. Service A also needs a shared secret to authenticate requests to Service B. Navigate to the ServiceA folder, run “dotnet user-secrets init”, and then “dotnet user-secrets set "ServiceB:ApiKey" "YOUR_SHARED_SECRET"”.

## Custom Exception Middleware (VG requirement):

Service A includes a custom exception middleware that converts thrown exceptions into standardized ProblemDetails responses following RFC 7807. The middleware is placed at the top of the pipeline using UseExceptionHandler. When an exception occurs anywhere in the request pipeline, the middleware captures the exception, maps it to an appropriate HTTP status code, and creates a ProblemDetails object containing status, title, detail, and the request path. This ensures consistent and predictable error responses across the entire API.

## How to trigger an error to see the middleware in action:

You can trigger the middleware by requesting a non‑existing resource, for example “GET /api/AiContent/99999”. You can also send an invalid request body or temporarily stop Service B and call the “/generate” endpoint. When an error occurs, the API returns a structured ProblemDetails response such as: { "status": 404, "title": "Not Found", "detail": "The requested content item does not exist.", "instance": "/api/AiContent/99999" }.

This demonstrates that the custom exception middleware is working correctly.

Technologies used include ASP.NET Core Web API, Scalar API documentation, HttpClient with Polly retry policies, custom middleware, User Secrets, an in‑memory repository for Service A, and an LLM provider for Service B.

This project is created for educational purposes as part of the Web API course.
