# CyberHeroes

**Platform:** TryHackMe  
**Room:** CyberHeroes

## Enumeration

**Step 1:** I opened the target IP address using the TryHackMe AttackBox and discovered a login interface.

**Step 2:** I inspected the page source code by pressing `Ctrl + U` and found a page named `login.html`.

I opened the `login.html` page and inspected its JavaScript source code. I discovered an authentication function containing a username and a reversed password.

### Discovered JavaScript Code

```javascript
function authenticate() {
    a = document.getElementById('uname')
    b = document.getElementById('pass')

    const RevereString = str => [...str].reverse().join('');

    if (a.value=="h3ck3rBoi" & b.value==RevereString("54321@terceSrepuS")) {
        // Authentication logic
    }
}
```

### Discovered Credentials

| Field | Value |
|---|---|
| Username | `h3ck3rBoi` |
| Reversed Password | `54321@terceSrepuS` |
| Actual Password | `SuperSecret@12345` |

## Exploitation

**Step 3:** I examined the JavaScript function:

```javascript
const RevereString = str => [...str].reverse().join('');
```

This function reverses a string.

I reversed the discovered password:

```text
54321@terceSrepuS
        ↓
SuperSecret@12345
```

**Step 4:** I entered the discovered username and reversed password into the login page.

**Step 5:** After successful authentication, the JavaScript code used an XMLHttpRequest to retrieve the response and display it inside the page.

I successfully obtained the flag.

## Key Takeaways

- Inspecting HTML source code can reveal hidden information.
- JavaScript code can expose client-side authentication logic.
- Reversible string transformations do not provide secure password protection.
- Client-side credentials should never be treated as secret.
- XMLHttpRequest can retrieve server responses without reloading the page.
