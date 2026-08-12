# Lab 07: Components and API Binding

## Lab Objective

**Build React components that consume the backend API; learn how explicit API contracts prevent binding errors.**

Now that the backend API is complete and tested, the frontend needs to consume it. This lab teaches you to build React components by explicitly including the API contract (exact response shape) in your prompts. When Claude understands what data the API returns, it generates components that bind correctly.

After this lab, you will be able to:

- Build React components from detailed, scoped prompts
- Include the API contract (request/response shapes) in prompts
- Use file references to point Claude at backend routes
- Bind component state to API responses correctly
- Understand why showing Claude the data shape leads to correct bindings

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-06 (backend complete, tested, and running)
- React basics (functional components, hooks, JSX)
- Understanding of async/await and fetch API

## Procedure

1. **Change to the project directory.** We're in the opsdeck folder. The backend server is running on http://localhost:3000.

    `student@bchd:~$` `cd opsdeck`

   Verify the server is running:

    `student@bchd:~/opsdeck$` `curl http://localhost:3000/health`

   > Expected: `{"status":"ok"}`

0. **Scaffold the frontend project.** Labs 02-06 only ever set up the backend — there is no React project, no `dev:frontend` script, and no `src/components/` directory yet. Create them now with Vite's React + TypeScript template:

    `student@bchd:~/opsdeck$` `npm create vite@latest frontend -- --template react-ts`

    `student@bchd:~/opsdeck$` `cd frontend && npm install && cd ..`

   Then add a `dev:frontend` script to the root `package.json` so it can be launched from the `opsdeck` directory alongside the backend's `dev` script:

   ```json
   "dev:frontend": "npm --prefix frontend run dev",
   ```

   > All component paths in this lab (e.g. `src/components/ServiceDashboard.tsx`) refer to `frontend/src/components/...` — inside the frontend project you just created, not the backend's `src/`.

0. **Verify the frontend scaffolding succeeded.** We check that Vite created the expected directory structure before proceeding.

    `student@bchd:~/opsdeck$` `ls frontend/src`

   > On Windows, use `dir frontend\src`
   >
   > You should see:
   > ```
   > App.tsx
   > App.css
   > main.tsx
   > index.css
   > vite-env.d.ts
   > ```
   >
   > If the `frontend/` directory doesn't exist or is empty, the Vite scaffolding failed. Check for npm errors in the output and run the command again.

0. **Start the frontend development server.** We launch it in a separate terminal. This compiles the React code and makes it available.

    `student@bchd:~/opsdeck$` `npm run dev:frontend`

   > Vite's default dev port is **5173**, not 3001 — the URL will be printed in the terminal (e.g. `http://localhost:5173/`). Use whatever port Vite actually reports for the rest of this lab.

0. **Start Claude Code.** We build the main ServiceDashboard component, which is the container that fetches services from the API.

    `student@bchd:~/opsdeck$` `claude`

0. **Important: Understand the `lastCheck` field serialization.** This is a subtle but important detail that affects all components that display timestamps.

   > The backend API response includes a `lastCheck: Date` field. However, **JSON serialization converts `Date` objects to ISO strings** (e.g., `"2026-08-10T12:00:00Z"`), so when the component receives the data, `lastCheck` is a string, not a `Date` object. When you need to format or manipulate it (e.g., showing "Updated 2 minutes ago"), wrap it first with `new Date(service.lastCheck)`. This works whether the value is already a string or a `Date` object, so it's safe to use everywhere.
   >
   > If you skip this wrapping, you'll get runtime errors like "Cannot read property `toLocaleTimeString` of undefined" when trying to format the timestamp directly. This is easy to miss because the TypeScript type says `Date` (making it look safe), but the runtime value is a string.

0. **Paste a detailed component prompt.** We include the exact API response shape. This ensures the component binds correctly to real API data.

   Paste this prompt:

   ```
   Build the ServiceDashboard component in frontend/src/components/ServiceDashboard.tsx.

   **Purpose:** Container component that fetches the service list from the backend API on mount.

   **Backend API contract (GET /services):**
   ```
   Request: GET http://localhost:3000/services
   Response: { services: Service[], total: number }
   
   Where Service is:
   {
     id: string;
     name: string;
     status: "healthy" | "degraded" | "down";
     uptime: number;
     lastCheck: string;  // ISO 8601 date string (arrives from JSON as string, not Date object)
     description?: string;
   }
   ```

   Example response:
   ```json
   {
     "services": [
       {
         "id": "svc-001",
         "name": "Auth Service",
         "status": "healthy",
         "uptime": 99.5,
         "lastCheck": "2026-08-10T12:00:00Z",
         "description": "Authentication service"
       }
     ],
     "total": 1
   }
   ```

   **Component requirements:**
   - Use useState to manage services, loading, error state
   - Use useEffect to fetch services on component mount
   - Fetch from: http://localhost:3000/services
   - Display the service list (or "No services found" if empty)
   - Use TypeScript with proper types
   - Handle errors gracefully (show error message, not crash)

   **Return:** ServiceDashboard component exported as default

   **No styling required yet** (plain HTML is fine; we'll add polish later)
   ```

0. **Review Claude's generated ServiceDashboard component.** Claude generates it with proper state management and API binding. You'll review the code to ensure it handles all three states (loading, success, error).

   > Accept if the component looks correct. Key things to check:
   > - useEffect fetches on mount
   > - useState for services, loading, error
   > - Proper fetch URL (http://localhost:3000/services)
   > - Data binding uses exact field names from API response
   > - Error handling with try/catch

0. **Build the ServiceList component.** This component renders the array of services. It's simpler because it just receives services as props.

   Paste this prompt:

   ```
   Build frontend/src/components/ServiceList.tsx component that receives services as props and renders a list.

   **Props:**
   services: Service[]  (as defined in the backend API)

   **Rendering:**
   - Render each service using the Service interface fields
   - Show: name, status (with color indicator), uptime, description (if available)
   - No action buttons yet (we'll add those in a challenge)
   - Use a simple <div> or <ul> for now
   ```

0. **Accept the generated ServiceList component.** Claude generates it to iterate over services and render each one.

   Accept the changes.

0. **Build the ServiceCard component.** This displays a single service with more detail.

   Paste this prompt:

   ```
   Build frontend/src/components/ServiceCard.tsx component for a single service.

   **Props:**
   service: Service  (as defined in the backend API)

   **Rendering:**
   - Show service name as a heading
   - Show status with a visual indicator (color: green for healthy, yellow for degraded, red for down)
   - Show uptime percentage
   - Show lastCheck timestamp (format as HH:MM:SS or similar)
   - Show description (if available)
   - Use a simple <div> with some basic styling (borders, padding)
   ```

0. **Build the SearchBar component.** This component enables filtering services by name and status.

   Paste this prompt:

   ```
   Build frontend/src/components/SearchBar.tsx component for searching and filtering services.

   **State:**
   - searchTerm: string (search by name)
   - statusFilter: "healthy" | "degraded" | "down" | "" (empty = all statuses)

   **Props:**
   - onSearch: (searchTerm: string, statusFilter: string) => void
   - onClear: () => void

   **Rendering:**
   - Text input for searching by name
   - Dropdown for filtering by status (options: All, Healthy, Degraded, Down)
   - Clear button to reset search

   When user types or changes status, call onSearch with updated values.
   ```

0. **Build the ServiceForm component.** This is a modal form for creating and editing services.

   Paste this prompt:

   ```
   Build frontend/src/components/ServiceForm.tsx component as a modal form for creating/editing services.

   **Props:**
   - isOpen: boolean (show/hide modal)
   - onClose: () => void
   - onSubmit: (service: Partial<Service>) => void
   - initialService?: Service (if editing; empty if creating)

   **Form fields:**
   - Name (required, text input)
   - Status (required, dropdown: healthy/degraded/down)
   - Uptime (required, number 0-100)
   - Description (optional, text area)

   **Rendering:**
   - Modal overlay with form
   - Submit and Cancel buttons
   - Show "New Service" title if creating, "Edit Service" if editing

   On submit, call onSubmit with form data. On cancel, call onClose.
   ```

0. **Wire the components together.** Every component above was built in isolation — nothing renders any of them yet. `frontend/src/App.tsx` is still Vite's starter template, `ServiceList` doesn't use `ServiceCard`, `SearchBar` isn't connected to anything, and `ServiceForm` doesn't actually call the API. Without this step, the next step's browser test would show you the default Vite starter page, not your dashboard. Paste this prompt:

   ```
   Wire the components together so the dashboard actually renders and works end to end.

   1. Replace frontend/src/App.tsx to render ServiceDashboard as the top-level component
      (remove the default Vite starter content).
   2. Update ServiceDashboard.tsx to:
      - Render SearchBar above the list, and filter the displayed services client-side by
        name (case-insensitive substring) and status based on SearchBar's onSearch
        callback; onClear resets to showing all fetched services.
      - Render services through ServiceList, and have ServiceList render one ServiceCard
        per service instead of its own inline markup.
      - Include an "Add Service" button that opens ServiceForm in create mode; on submit,
        POST the new service to http://localhost:3000/services, then refetch the service
        list and close the form.

   Keep this scoped to wiring — don't change the visual design beyond what's needed to
   make these pieces work together.
   ```

   > Review the diff across all four files before accepting — this single prompt touches `App.tsx`, `ServiceDashboard.tsx`, and `ServiceList.tsx`.

0. **Test all components in the browser.** We open the frontend (check your terminal for Vite's actual port, typically http://localhost:5173) and verify the dashboard loads and displays services correctly. Make sure the backend (`npm run dev`) is still running in another terminal — the frontend fetches from it directly.

    `student@bchd:~/opsdeck$` `open http://localhost:5173`

   > Or open your browser manually and navigate to the URL Vite printed
   >
   > Verify:
   > - ServiceDashboard loads and fetches services (all 8 seed services should appear)
   > - Services are displayed correctly, one ServiceCard per service
   > - Typing in the search box or changing the status dropdown filters the list live
   > - Clicking "Add Service" opens the form modal; submitting it adds a new service to the list and closes the modal
   > - No errors in the browser console (open DevTools to check)

0. **END CHALLENGE: Build a StatsPanel component from scratch.** You'll practice building a component with the API contract approach.

   Build a new component: StatsPanel that shows:
   - Total number of services
   - Number of healthy services
   - Number of degraded services
   - Number of down services

   Write a detailed prompt that:
   - Shows the backend API contract (GET /services response)
   - Shows how to calculate the stats (count services by status)
   - Shows the desired component output/rendering

   Build it and test it in the dashboard.

## Conclusion

You've built a complete React frontend that consumes the backend API. The key learning: when you show Claude the exact API contract (request/response shapes), it generates components that bind correctly. No guessing, no mismatches.

In Lab 08, you'll add loading, error, and empty states to make the dashboard feel polished and professional.

## Challenges

**Bronze:** Add a new prop to an existing component and verify the dashboard still renders correctly.

**Silver:** Build a new component (e.g., ServiceDetails for showing a single service) that fetches its own data from the API. Include the API contract in your prompt.

**Gold:** Refactor the API fetching logic into a custom hook (e.g., `useServices`). Write a detailed prompt that creates the hook, then update ServiceDashboard to use it.

## Resources

- [React Hooks Documentation](https://react.dev/reference/react/hooks)
- [useState and useEffect Guide](https://react.dev/reference/react/useState)
- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [React Component Structure](https://react.dev/learn/your-first-component)
- OpsDeck API Spec: See `../reference/starter-repo-structure.md`
- Backend Routes: See `../reference/reference-repo/src/routes/services.ts`
