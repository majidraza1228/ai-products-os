# Build Guide

> How to go from an idea worth testing to a product people can use. It works with any stack, any AI coding tool, or a no-code tool.

This guide covers the hands-on part of the [builder path](../../README.md#the-builder-path).

---

## The four guides

| Guide | Builder path stage | Use it to |
|---|---|---|
| [1. Prototype](prototype.md) | Test | Find out if the idea works before you build it properly |
| [2. Build with AI](build-with-ai.md) | Build | Turn a PRD into working software in small, checked steps |
| [3. Test AI quality](test-ai-quality.md) | Build | Check that AI features give good answers. Skip it if your product has no AI features |
| [4. Go live](go-live.md) | Launch | Put it online safely, with a way to see problems and undo them |

The [PRD](../PRD-template.md) sits between guides 1 and 2. Write it after the prototype, when you know what is worth building.

---

## Before you build

- [ ] Real users have tried a prototype, and you decided to go ahead
- [ ] The PRD names one user, one problem and one main success metric
- [ ] Every "Must" user story has acceptance criteria someone could test
- [ ] "Out of Scope for V1" is filled in

If you can't tick these, go back. Building faster doesn't fix an unclear problem.

---

## Choose how to build

Pick the simplest option that can test your main success metric.

| Option | Good fit | Watch out for |
|---|---|---|
| **No-code tool** | Forms, simple workflows, internal tools | Limits on custom behavior, moving your data out later |
| **AI app builder** | Simple web apps, fast first versions | Code you haven't read, weak access rules |
| **AI coding tool in your own repo** | Products you plan to maintain and grow | Needs tests, reviews and some technical judgment |

Write down your choice and the reason in your project's decision log (`product-os/decisions/log.md`).

---

## When the build is done

- [ ] Every "Must" acceptance criterion passes, and you checked it yourself
- [ ] Someone other than you completed the main task without help
- [ ] AI features meet the pass mark you set in [Test AI quality](test-ai-quality.md)
- [ ] Known problems are written down, and none of them blocks the main task

Then move on to [Go live](go-live.md).
