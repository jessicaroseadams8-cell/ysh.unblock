# ysh.<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>School Network Sign-In</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 1.5rem;
      font-family: system-ui, -apple-system, sans-serif;
      background: #f4f4f5;
      color: #18181b;
    }
    .card {
      width: 100%;
      max-width: 440px;
      padding: 2rem;
      border: 1px solid #e4e4e7;
      border-radius: 14px;
      background: #fff;
      box-shadow: 0 8px 30px rgba(0, 0, 0, 0.06);
    }
    h1 {
      margin: 0 0 0.4rem;
      font-size: 1.35rem;
    }
    p.sub {
      margin: 0 0 1.25rem;
      color: #52525b;
      font-size: 0.95rem;
      line-height: 1.45;
    }
    label {
      display: block;
      font-size: 0.875rem;
      font-weight: 600;
      margin-bottom: 0.4rem;
    }
    .row {
      display: flex;
      gap: 0.5rem;
    }
    input[type="email"] {
      flex: 1;
      padding: 0.7rem 0.8rem;
      border: 1px solid #a1a1aa;
      border-radius: 8px;
      font-size: 1rem;
    }
    input[type="email"]:focus {
      outline: 2px solid #18181b;
      outline-offset: 1px;
    }
    button {
      padding: 0.7rem 1.1rem;
      border: 0;
      border-radius: 8px;
      background: #18181b;
      color: #fff;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover { background: #27272a; }
    .status {
      min-height: 1.25rem;
      margin: 0.65rem 0 0;
      font-size: 0.875rem;
      color: #b91c1c;
    }
    .status.ok { color: #15803d; }
    .logout {
      margin-top: 1.25rem;
      background: #e4e4e7;
      color: #18181b;
    }
    .logout:hover { background: #d4d4d8; }
    [hidden] { display: none !important; }
  </style>
</head>
<body>
  <main class="card" id="school-gate">
    <h1>School Network Sign-In</h1>
    <p class="sub">Enter your school email address to pass the firewall gate and continue.</p>

    <form id="school-gate-form" novalidate>
      <label for="school-email">School Email</label>
      <div class="row">
        <input
          id="school-email"
          name="email"
          type="email"
          inputmode="email"
          autocomplete="username"
          placeholder="name@school.edu.au"
          required
        />
        <button type="submit">Continue</button>
      </div>
      <p id="gate-status" class="status" aria-live="polite"></p>
    </form>
  </main>

  <main class="card" id="protected-content" hidden>
    <h1>Access Granted</h1>
    <p class="sub">Signed in as <strong id="signed-in-email"></strong>.</p>
    <!-- Replace this area with your actual site content or redirect -->
    <button type="button" class="logout" id="logout-btn">Sign out</button>
  </main>

  <script>
    (function () {
      // Change this to your school's email domain(s)
      const ALLOWED_DOMAINS = ["school.edu.au"];
      const STORAGE_KEY = "school_gate_email";

      const gate = document.getElementById("school-gate");
      const content = document.getElementById("protected-content");
      const form = document.getElementById("school-gate-form");
      const input = document.getElementById("school-email");
      const status = document.getElementById("gate-status");
      const emailDisplay = document.getElementById("signed-in-email");
      const logoutBtn = document.getElementById("logout-btn");

      function isAllowed(value) {
        const email = value.trim().toLowerCase();
        const parts = email.split("@");
        if (parts.length !== 2 || !parts[0]) return false;
        const domain = parts[1];
        return ALLOWED_DOMAINS.some(
          (allowed) => domain === allowed || domain.endsWith("." + allowed)
        );
      }

      function unlock(email) {
        sessionStorage.setItem(STORAGE_KEY, email);
        emailDisplay.textContent = email;
        gate.hidden = true;
        content.hidden = false;
      }

      function lock() {
        sessionStorage.removeItem(STORAGE_KEY);
        input.value = "";
        status.textContent = "";
        content.hidden = true;
        gate.hidden = false;
      }

      const saved = sessionStorage.getItem(STORAGE_KEY);
      if (saved && isAllowed(saved)) {
        unlock(saved);
      }

      form.addEventListener("submit", function (e) {
        e.preventDefault();
        const email = input.value.trim().toLowerCase();
        if (!isAllowed(email)) {
          status.textContent =
            "Please enter a valid school email (" + ALLOWED_DOMAINS.join(", ") + ").";
          status.classList.remove("ok");
          input.focus();
          return;
        }
        status.textContent = "Verified.";
        status.classList.add("ok");
        unlock(email);
      });

      logoutBtn.addEventListener("click", lock);
    })();
  </script>
</body>
</html>

