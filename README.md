# Part F

Q1: Your project answered one question last week and a second one this week. Name both questions, say which one your policy answers, and point at the file that answers the other.

A1: Last week, my project answered “Who is signed in?” through `Auth::attempt()` in `LoginController.php`. This week, `MedicinePolicy.php` answers “What can they do?” by checking the user’s role for medicine actions.

Q2: role is not in your User model's $fillable, and yet you set it and saved it in Tinker. Explain why both of those are true, and say what $fillable is actually guarding you against.

A2: In Tinker, I assigned the `role` property directly and saved the user; that is different from mass assignment, so `$fillable` does not prevent it. `$fillable` protects array-based operations such as `User::create()` from accepting unapproved fields, and my `RegisterController.php` only validates name, email, and password.

Q3: A signed-in non-admin typing your create address gets a 403. A guest typing the same address gets your login page. Say which layer produced each response, and why the two are deliberately different.

A3: A signed-in non-admin passes the `auth` middleware, but `Gate::authorize()` checks the policy and returns a 403 when the role is not `admin`. A guest is redirected to login by the `auth` middleware before the controller’s policy check runs.

Q4: Your list and detail pages are still open to everybody, and your policy says so. Explain why that is a decision and not something you forgot.

A4: The medicine list and detail pages are public, and `MedicinePolicy.php` reflects that by allowing `viewAny()` and `view()`. This is intentional: visitors can browse medicines, while the policy restricts who can change them.

Q5: The same rule is read by your controller and by your list page. What would go wrong if you had written that role check in both places by hand instead of in a policy?

A5: The two checks could drift and show controls that the controller rejects—or hide controls from someone allowed to use them. The policy keeps the rule in one place; the controller enforces it, while the view uses it to show or hide controls.

Q6: What does SESSION_LIFETIME count, what does it not count, and why was there no warning before you found yourself logged out?

A6: In my project, `SESSION_LIFETIME` sets how many minutes a session can remain inactive before it expires; activity refreshes that idle period, so it is not a maximum total time since login. There was no warning because the app has no countdown or expiry notice—the session expires, and the next protected request sends me to the login page.
