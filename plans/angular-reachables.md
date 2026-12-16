# Reachables for Angular: templates, inputs and services

| | |
| --- | --- |
| Epic | https://github.com/AppThreat/atom/issues/449 |
| AI use | Pair, for the deliverables I take on myself |
| Corpus | [angular-reachables.corpus.json](angular-reachables.corpus.json) |

## Why

atom's reachables decide which flows of an Angular application cdxgen reports. On atom 4.0.7 with chen 4.0.9 and atom-parsetools 2.0.3 I found defects in how astgen, chen and atom follow Angular code. AppThreat/atom#245 asked whether framework-aware analysis is in scope for atom, and the answer there was "Agreed". AppThreat/chen#201 added the chen code that the deliverables D2 to D6 below are about.

## Scope

D1 also changes how astgen lowers Alpine directives. D4 and D5 change code that runs for every JavaScript project. One way to fix D2's last case has astgen emit every element, which changes astgen's output for every HTML page.

## Approach

Each deliverable is a sub-issue with a reproduction built from npm packages. D1 runs astgen from atom-parsetools 2.0.3, and D2 to D6 run atom 4.0.7 with the same atom-parsetools. Each sub-issue links the lines that decide each defect at the head of the default branch. The corpus manifest names the three public applications that the sub-issues ran atom on, at the commits they link. Where there are several ways to fix a defect the sub-issue asks which to take.

## Deliverables

### D1. astgen: three kinds of binding in an HTML template are lowered wrong

A pipe inside brackets, a value in single quotes and a binding inside an HTML comment. Done when the
sub-issue's reproduction prints each binding as Angular reads it.

### D2. AngularRecognizer: six cases where a template and a component are paired wrong

A `templateUrl` without `./`, a selector that is the start of another element's name and an element that stands only inside a comment of an inline template. A selector that names an element and an attribute, and a directive applied by its attribute without brackets. A child rendered in a `templateUrl` file by an element that astgen leaves out. That case waits for a choice in the sub-issue. Done when the six are fixed.

### D3. AngularRecognizer: an input bound to a member the parent declares can lose its source

The sub-issue asks whether `fedInputs` should leave such an input a source or `bridgeInputs` should follow what the
bound expression gives. Done when the chosen change is merged.

### D4. MemberTaintBridge: a field a method fills from its parameter is not followed when the method has no source

The sub-issue asks whether `MemberTaintBridge.run` should follow a field from a write whose value holds a
parameter. Done when the choice is made and any change it brings is merged.

### D5. Angular: rxjs callbacks and HttpClient request chains

The sub-issue asks two things. The first is whether the parameter of a callback after a `map` or a switching operator should be a source only when that operator returns something derived from its input. Today it is one whatever the operator returns. The second is whether `isApiChaining` should drop an HttpClient request chain, which it keeps today. `isApiChaining` drops a flow from a `service-ingress` source when the tags of its sink are all among `http-client`, `http` and `ssrf`. The sub-issue also shows a chain written with `await` whose second request's URL is tagged `http-client` and which is kept all the same. Done when the chosen changes for both and a fix for the `await` case are merged.

### D6. Angular: chen names the wrong package for two kinds of call

A call chained on `inject(...)` gets the purl of `@angular/core`, and the first part of a project file's
path is taken for a package. Done when both are fixed.

## Risks and open questions

The changes I tried for D3 and D4 also add wrong flows, as their sub-issues show.

## Outcome

Filled in when the work ends.
