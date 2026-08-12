# Lab 08: State, Loading, and Error Handling

## Lab Objective

**Add loading states, error states, and empty states to frontend components; understand why these "polish" details separate professional apps from "it works on my machine."**

The components from Lab 07 work in the happy path (data loads successfully). But what happens when the network is slow, the API fails, or the data is empty? Professional applications handle all three states gracefully. This lab teaches you to add visual feedback for loading, error, and empty conditions.

After this lab, you will be able to:

- Implement loading states (spinners, "Loading..." messages)
- Implement error states (error messages, retry buttons)
- Implement empty states (user-friendly "No results" messages)
- Test all three states manually in the browser
- Understand why these states matter more than you think

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-07 (backend complete, frontend components built)
- Understanding of React conditional rendering
- Frontend dev server running

## Procedure

1. **Change to the project directory.** We're in the opsdeck folder. The frontend is running and shows the dashboard.

    `student@bchd:~$` `cd opsdeck`

0. **Start Claude Code.** We enhance ServiceDashboard with loading state, which shows a spinner while fetching data.

    `student@bchd:~/opsdeck$` `claude`

0. **Paste a prompt to add loading state.** We update the ServiceDashboard component.

   Paste this prompt:

   ```
   In frontend/src/components/ServiceDashboard.tsx, add a loading state.

   **Current state:**
   - useEffect fetches services on mount
   - Shows services after fetch completes
   - No loading feedback while fetching

   **Add:**
   - Add a loading state: const [isLoading, setIsLoading] = useState(true)
   - Set isLoading=true before fetch starts
   - Set isLoading=false when fetch completes (success or error)
   - While isLoading is true, show: <div>Loading services...</div>
   - After loading completes, show the services list

   Example render logic:
   if (isLoading) return <div>Loading services...</div>;
   return <ServiceList services={services} />;
   ```

0. **Accept Claude's loading state implementation.** Claude adds the loading state management and conditional rendering.

   Accept the changes.

   > **You may see no diff at all.** ServiceDashboard already got a loading state when it was wired together in Lab 07 (the prompt there explicitly required `useState` for loading and a spinner while fetching). If Claude reports the file already does this, that confirms the earlier work was correct — it's not a sign this lab is broken. The error-state and empty-state prompts below are not no-ops, though: Lab 07's wiring never added a retry button or a distinct "no results" message, so those two steps do add real functionality.

0. **Test the loading state in the browser.** It should show briefly while data loads.

   Open your frontend dev server's URL (check the terminal — Vite typically uses http://localhost:5173, but may pick a different port if that one's busy) and look for the "Loading services..." message. It should appear briefly before services show. If you want to see it longer, slow down your network in Browser DevTools (Network tab → throttle to "Slow 3G").

0. **Add error state to ServiceDashboard.** This shows a user-friendly error message if the API fails.

   Paste this prompt:

   ```
   In frontend/src/components/ServiceDashboard.tsx, add error state.

   **Add:**
   - Add error state: const [error, setError] = useState<string | null>(null)
   - Set error=null when fetch starts
   - Set error=<message> if fetch fails
   - While error is set, show:
     <div>
       <p>Error loading services: {error}</p>
       <button onClick={() => fetchServices()}>Retry</button>
     </div>
   - Add a retry function that re-runs the fetch

   **Render logic:**
   if (error) return <div>Error: {error} <button>Retry</button></div>;
   if (isLoading) return <div>Loading...</div>;
   return <ServiceList />;
   ```

0. **Accept the error state implementation.** Claude adds error state and retry logic.

   Accept the changes.

0. **Test the error state by breaking the API URL.** We trigger an error to verify error handling works.

   In `frontend/src/components/ServiceDashboard.tsx`, find the `API_URL` constant near the top of the file and change it to something invalid (e.g., `http://localhost:9999/services`). Save the file — Vite's hot reload will pick up the change automatically (a manual browser refresh also works if you don't see it update). You should see:

   ```
   Error loading services: Failed to fetch
   [Retry] button
   ```

   > Click Retry. It should still fail (because the URL is still broken). Now change `API_URL` back to `http://localhost:3000/services`, save again, and click Retry — verify it recovers and all 8 services reappear.

0. **Add empty state to ServiceDashboard.** When the API returns an empty list, show a user-friendly message instead of a blank page.

   Paste this prompt:

   ```
   In frontend/src/components/ServiceDashboard.tsx, add empty state.

   **Add:**
   - After services load successfully, check if services.length === 0
   - If empty, show: <div>No services found. Create one to get started.</div>
   - If not empty, show the ServiceList component

   **Render logic:**
   if (error) return <div>Error: {error} <button>Retry</button></div>;
   if (isLoading) return <div>Loading...</div>;
   if (services.length === 0) return <div>No services found. Create one to get started.</div>;
   return <ServiceList services={services} />;
   ```

0. **Accept the empty state implementation.** Claude adds the empty state check.

   Accept the changes.

0. **Test the empty state.** Delete all services via the API (or manually clear the data) and refresh the browser. You should see the empty state message.

   To delete all services, you can call the DELETE endpoint for each service, or restart the backend (which resets the in-memory data):

    `student@bchd:~/opsdeck$` `npm run dev`

   > Then the seed data loads again with 8 services

0. **Enhance the loading state with a polished spinner.** This is optional but recommended for a professional feel.

   Paste this prompt:

   ```
   In frontend/src/components/StateIndicators.tsx (create this file if it doesn't exist), 
   build a LoadingSpinner component that shows a nice loading message.

   **Component:**
   - Simple spinner (can be just an animated text like "Loading ..." or "●●●")
   - Show message: "Loading services..."
   - Return a simple <div> with the spinner and message

   Export it as: export const LoadingSpinner = () => { ... }
   ```

0. **Update ServiceDashboard to use the LoadingSpinner component.** We replace plain text with the reusable component.

   Paste this prompt:

   ```
   In frontend/src/components/ServiceDashboard.tsx, import and use the LoadingSpinner component.

   Replace:
   if (isLoading) return <div>Loading services...</div>;

   With:
   if (isLoading) return <LoadingSpinner />;

   Update the import at the top of the file.
   ```

0. **END CHALLENGE: Add states to another component.** You'll practice adding loading, error, and empty states to a different component.

   Add loading, error, and empty states to the SearchBar component. When the user searches, show a "Searching..." message while filtering. If the search returns no results, show "No services match your search."

   Write detailed prompts for each state and test them in the browser.

## Conclusion

You've transformed a basic dashboard into a professional-feeling application with proper feedback for all three states: loading, success, and error. Users now understand what's happening at every step, instead of staring at a blank page wondering if anything is working.

In Lab 09, you'll learn to debug visual issues using Browser Developer Tools.

## Challenges

**Bronze:** Change the loading message to something more creative (e.g., "Fetching service status..." or "Gathering telemetry...").

**Silver:** Add retry logic to the error state. When retry is clicked, clear the error and re-fetch. Test by breaking the API URL and verifying retry works.

**Gold:** Add optimistic updates: when the user creates a new service, add it to the list immediately (before the API responds), then remove it if the API fails. Test by creating a service and observing the instant UI update.

## Resources

- [React Async Patterns](https://react.dev/learn/synchronizing-with-effects)
- [Conditional Rendering in React](https://react.dev/learn/conditional-rendering)
- [Error Handling Best Practices](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- [Loading State UI Patterns](https://www.nngroup.com/articles/page-load-time-perception/)
- OpsDeck API Spec: See `../reference/starter-repo-structure.md`
