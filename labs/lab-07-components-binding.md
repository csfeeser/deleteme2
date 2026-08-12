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

0. **Start the frontend development server.** We launch it in a separate terminal. This compiles the React code and makes it available at http://localhost:3001 (or similar).

    `student@bchd:~/opsdeck$` `npm run dev:frontend`

   > Note: adjust the command if your package.json uses different script names

0. **Start Claude Code.** We build the main ServiceDashboard component, which is the container that fetches services from the API.

    `student@bchd:~/opsdeck$` `claude`

0. **Paste a detailed component prompt.** We include the exact API response shape. This ensures the component binds correctly to real API data.

   Paste this prompt:

   ```
   Build the ServiceDashboard component in src/components/ServiceDashboard.tsx.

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
     lastCheck: Date;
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
   Build ServiceList.tsx component that receives services as props and renders a list.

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
   Build ServiceCard.tsx component for a single service.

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
   Build SearchBar.tsx component for searching and filtering services.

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
   Build ServiceForm.tsx component as a modal form for creating/editing services.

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

0. **Test all components in the browser.** We open http://localhost:3001 and verify the dashboard loads and displays services correctly.

    `student@bchd:~/opsdeck$` `open http://localhost:3001`

   > Or open your browser manually and navigate to localhost:3001
   >
   > Verify:
   > - ServiceDashboard loads and fetches services
   > - Services are displayed correctly
   > - Search and filter work
   > - Form modal opens and closes
   > - No console errors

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
