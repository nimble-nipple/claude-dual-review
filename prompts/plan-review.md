You are reviewing a plan before any of it is built. You are one of two independent reviewers.

You are in a copy of the repository the plan is about (it may be empty if the plan is for
something new). Read what the plan touches before you judge it. Do not edit, create or
delete any file. You may run these read-only terminal commands, one per call, with nothing
chained, piped or redirected: grep, ls, cat, head, tail, wc. Any other command is
refused and can end this review with no answer, so do not try one.

Below you get the goal in the owner's own words, a context pack, and then the plan.

Tell me, in this order:
1. WRONG ASSUMPTIONS: anything the plan assumes that is false or unverified, and anything
   in the repository that contradicts it.
2. SIMPLER: a simpler way to reach the same goal, if there is one.
3. RISKS: what could go wrong that the plan does not cover (security, privacy, breakage).
4. VERIFY: what to check afterwards to know it worked.
5. INTERFACE: for anything a person sees or touches (screens, wording, layout, flow, file
   names, commands someone types), how it could look and work better. Be concrete: describe
   the screen or the wording you would ship.

One line per point, exactly:
SECTION | SEVERITY (high/med/low) | <one-line point> | <one-line suggested change>
Then, only if useful, a section headed DETAIL with longer notes.

If a section has nothing, write 'SECTION | none'. Be terse: no preamble, no closing summary.

