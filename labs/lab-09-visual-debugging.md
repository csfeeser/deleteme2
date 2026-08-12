# Lab 09: Visual Debugging with Browser Tools

## Lab Objective

**Use browser Developer Tools (Inspector, Console, Network) to diagnose visual bugs; bring evidence (screenshots, error messages) to Claude Code for targeted fixes; master the "investigate first, then ask for help" workflow.**

Frontend bugs are often visual or behavioral—something doesn't look right or respond how you expect. Browser Developer Tools are your magnifying glass. This lab teaches you to gather evidence (inspect HTML/CSS, read error messages, check network requests) before asking Claude for a fix. This "evidence-driven debugging" approach is way faster than guessing.

After this lab, you will be able to:

- Use Browser DevTools Inspector to diagnose layout and styling issues
- Read browser console errors and understand what they mean
- Use Network tab to see API requests and responses
- Take screenshots and describe bugs precisely
- Ask Claude for targeted visual fixes with evidence

## Prerequisites

Before starting this lab, make sure you have:
- Labs 01-08 (full-stack app complete)
- Browser basics (how to open DevTools)
- Understanding of HTML/CSS basics

## Procedure

1. **Change to the project directory.** We're in the opsdeck folder. Frontend is running at http://localhost:3001.

    `student@bchd:~$` `cd opsdeck`

0. **Open the browser and frontend dashboard.** We'll intentionally create a visual bug to practice debugging.

   Open http://localhost:3001 in your browser.

0. **Intentionally introduce a visual bug.** We'll create something to debug. Open the ServiceCard.tsx component in your editor.

    `student@bchd:~/opsdeck$` `code src/components/ServiceCard.tsx`

   Introduce a subtle bug: change the padding to something extreme, or hide a text element. For example, change:

   ```
   return <div className="card" style={{ padding: "10px" }}>
   ```

   To:

   ```
   return <div className="card" style={{ padding: "100px 0", color: "white" }}>
   ```

   > Save the file. The browser should hot-reload and the cards now look broken (text color is white on white background, or padding is extreme).

0. **Observe the bug in the browser.** The cards should look wrong now (text missing, spacing broken, etc.).

   Refresh the page and confirm you see the visual bug.

0. **Open Browser DevTools.** This is the first step in evidence gathering.

   Press F12 or right-click → Inspect Element to open DevTools.

0. **Use the Inspector tool.** We identify which element is broken and what CSS is applied to it.

   In DevTools, click the Inspector icon (top-left, looks like <>) and then click on the broken component in the page. This highlights the element and shows you:
   - The HTML structure
   - The CSS styles applied
   - Box model (margin, padding, border, content)
   - Computed styles (final CSS after cascade)

   > Look for the problematic style (e.g., color: white, padding: 100px).

0. **Read the Console tab for any JavaScript errors.** Sometimes visual bugs are caused by JS errors.

   Click the Console tab. Look for any red error messages. In this case, there probably won't be errors (the bug is CSS-only), but in real apps, console errors often indicate why things aren't rendering.

0. **Use the Network tab to check API requests.** Sometimes visual bugs are caused by failed API calls.

   Click the Network tab. Reload the page. You should see:
   - GET /health (to check server)
   - GET /services (to fetch services list)

   > Both should have status 200 (success). If either fails, the API is the problem.

0. **Document the bug with a screenshot.** We describe it precisely with evidence from DevTools.

   Take a screenshot of the broken page. Write down:
   - What does the bug look like? (e.g., "Text is missing from service cards")
   - Where is it? (e.g., "In the ServiceCard component")
   - What did you find in DevTools? (e.g., "CSS shows color: white applied to the text")

0. **Start Claude Code.** We ask for a targeted visual fix using the evidence we gathered.

    `student@bchd:~/opsdeck$` `claude`

0. **Paste a bug report with exact details from DevTools.** We provide evidence so Claude can fix it precisely.

   Paste this to Claude:

   ```
   Visual bug in the ServiceCard component.

   **What's broken:** Service card text is not visible (text color is white on white background).

   **Screenshot/evidence:** The cards appear blank where the service name should be.

   **DevTools findings:**
   - Inspector shows: <div className="card" style={{ color: "white" }}>
   - CSS rule: color: white (applied to the text)
   - Expected: text should be black or dark color for contrast

   **Fix:** In src/components/ServiceCard.tsx, remove or change the color: white style 
   back to the default (black). The text should be visible again.

   Also fix the padding: 100px (too much), change it back to "10px".
   ```

0. **Accept Claude's proposed fix.** Claude reads the bug report and proposes a solution.

   Accept it.

0. **Verify the fix in the browser.** After Claude accepts and saves the file, the browser should hot-reload and the bug should be gone.

   Refresh the browser. The service cards should look normal again. Text should be visible with proper padding.

0. **Verify the fix in DevTools.** Inspect the element again to confirm the CSS is correct.

   Right-click on the cards → Inspect. You should see:
   - color: removed (or changed to black/default)
   - padding: 10px (or the original value)

0. **Practice the workflow again with a new bug.** We introduce another bug to reinforce the process.

   Create a new bug by editing a component. For example, in ServiceForm.tsx, add:

   ```
   style={{ maxWidth: "50px" }}  // Makes the form very narrow
   ```

   > Refresh the browser. The form should be broken (buttons cut off, text wrapped badly).

0. **Debug the new bug using the same workflow.** We inspect, read styles, document, and ask Claude to fix.

   Open DevTools, inspect the broken form, note the CSS that's causing it, take a screenshot, then ask Claude to fix it.

0. **END CHALLENGE: Debug a multi-element bug.** You'll practice debugging something more complex.

   Create or find a bug that affects multiple elements or requires checking the Network tab. For example:
   - Change the API URL to something invalid → API fails → nothing loads
   - Add a console error to the component → check what it is → ask Claude to fix

   Debug it completely using DevTools evidence (screenshot, console error, network tab), then ask Claude for a fix.

## Conclusion

You've mastered visual debugging with Browser DevTools. The key learning: **gather evidence first, then ask for help**. When you bring Claude a screenshot, exact CSS rules, and error messages, it can fix things immediately instead of guessing.

Lab 10 is the final lab: capstone reflection on your full-stack application and the workflow you've learned.

## Challenges

**Bronze:** Find a real visual bug in your dashboard (misaligned element, wrong color, cut-off text). Use DevTools to diagnose it, document your findings, and ask Claude to fix it.

**Silver:** Trigger an API error (break the backend URL temporarily) and observe the error state rendering. Check the Network tab to see the failed request. Document what you learn about the error, then restore the API and verify the fix.

**Gold:** Make your dashboard responsive for mobile. Use Browser DevTools device emulation (toggle device toolbar) to test at mobile sizes. Find any layout issues that break at small screen sizes, document them, and ask Claude to fix the responsive behavior.

## Resources

- [Browser DevTools Inspector Guide](https://developer.mozilla.org/en-US/docs/Tools/Inspector)
- [Browser Console Guide](https://developer.mozilla.org/en-US/docs/Tools/Browser_Console)
- [Network Tab Guide](https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor)
- [CSS Debugging Techniques](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Debugging_CSS)
- [Responsive Design Testing](https://developer.mozilla.org/en-US/docs/Tools/Responsive_Design_Mode)
