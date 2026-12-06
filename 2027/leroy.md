---
title: "Keynote: Static checking of exceptions and effects: why? why not? how?"
layout: talk
active: bob2027
speaker: Xavier Leroy
language: english
portrait: leroy.jpg
time: 09:00-10:00
type: Vortrag
head: 2027
edition: "2027"
---

A common error in programs that use exceptions for error reporting is
forgetting to handle certain exceptions, resulting in abrupt termination on
unhandled exceptions.  Similarly, unhandled effects are a concern in
programs written with user-defined effects and effect handlers.  If the
language is statically typed, it seems obvious that its type systems should
track exceptions and effects, and guarantee that they are properly
handled.  But is it really?  Currently, only one mainstream language (Java)
has statically-checked exceptions; another (C++) has essentially abandoned
checked exceptions; and the only mainstream language with user-defined
effects (OCaml) does not reflect them in types.  In this talk, I will
reflect on this tension between checked and unchecked exceptions, as a
programmer and as a language designer.  Then, I will discuss two approaches
in more detail: type and effect systems that use row types and row
polymorphism, and the Scala 3 approach in which exceptions and effects are
treated as capabilities.

### Xavier Leroy

Xavier Leroy is the principal designer of the OCaml programming language
as well as the CompCert verified compiler of C.  Both systems have won
multiple awards, among them the ACM SIGPLAN Programming Languages
Software Award and the ACM Software Systems Award.  Xavier is a
professor at Collège de France, where he holds the chair of software
sciences, and a member of Académie des sciences.
