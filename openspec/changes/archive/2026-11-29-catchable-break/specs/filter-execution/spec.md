# Spec Delta

## MODIFIED Requirements

### Requirement: Distinguish runtime errors from control flow
Data failures SHALL raise `ZaruRuntimeError` during consumption and carry the error value. `try` and `?` SHALL handle data failures and lexical breaks that reach the protected body, as in jq 1.8.2. A break not intercepted first SHALL end the matching active label body. Compile failures and halt signals SHALL NOT be catchable. `error(null)` SHALL carry null. Results emitted before a later error or break SHALL remain observable.

#### Scenario: Catch after an earlier result
- **WHEN** `try (1, error("bad")) catch .` is consumed
- **THEN** it yields 1 followed by the string `bad`

#### Scenario: Error without catch
- **WHEN** `(1, error("bad"))` is consumed without a handler
- **THEN** the first result is 1 and subsequent consumption throws `ZaruRuntimeError` carrying `bad`

#### Scenario: Failed iterator is terminal
- **WHEN** an iterator has thrown an uncaught `ZaruRuntimeError` and its consumer calls `moveNext` again
- **THEN** `moveNext` returns false without replaying values, work, or the exception

#### Scenario: Catch receives the break value
- **WHEN** `[label $a | try (1, break $a, 2) catch .]` runs on null
- **THEN** it yields `[1,{"__jq":0}]`

#### Scenario: Suppression leaves alternatives outside the protected body
- **WHEN** `[label $a | (1, break $a, 9)?, 2]` and `[label $a | (try break $a), 2]` run on null
- **THEN** they yield `[1,2]` and `[2]`, respectively

#### Scenario: Label numbers follow activation order
- **WHEN** `[(label $a | 0), (range(2) | label $b | try break $b catch .)]` runs on two independent iterators
- **THEN** each yields `[0,{"__jq":1},{"__jq":2}]`

#### Scenario: A rethrown break reaches the active target label
- **WHEN** `[(label $a | label $b | (try (1, break $a) catch error(.)), 4), 5]` runs on null
- **THEN** it yields `[1,5]`

#### Scenario: A rethrow must equal the break value
- **WHEN** `[try (label $a | try break $a catch error({"__jq":0.0})) catch ., 9]` runs on null
- **THEN** the active label consumes the rethrow and the filter yields `[9]`, because the ID equals zero numerically
- **WHEN** `[try (label $a | try break $a catch error(. + {extra:1})) catch ., 9]` runs on null
- **THEN** the extra field prevents a match and the filter yields `[{"__jq":0,"extra":1},9]` through the outer catch

#### Scenario: Completed handlers do not catch errors from their continuation
- **WHEN** `[label $a | try ((try 1 catch "wrong") | break $a) catch .]` and `[try ((label $a | try break $a catch .) | error(.)) catch .]` run on null
- **THEN** each yields `[{"__jq":0}]` through the outer `try`, without the completed `try` or label intercepting the error

#### Scenario: A downstream rethrow is a terminal runtime error
- **WHEN** `(label $a | try (1, break $a) catch .) | if . == 1 then . else error(.) end` runs on null
- **THEN** the first pull yields `1`, the second throws `ZaruRuntimeError` carrying `{"__jq":0}`, and the third returns `false`
