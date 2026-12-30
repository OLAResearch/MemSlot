# MemSlot

**One library for parametric LLM memory.**

MemSlot is a Python library and sharing format for parametric LLM memory: knowledge held in trained or updated numbers, kept apart from the base model's ordinary weights. It gives different families of memory one small interface, so a memory can be trained once, shared, and attached to every model it fits.

> [!NOTE]
> MemSlot is at the design stage. There is no code to install yet, and the interface below may change before v0.1.

## Why MemSlot

Parametric memory methods are usually released as separate research code, each with its own format and loading steps. Comparing two methods, combining them, or reusing someone else's trained memory means rewriting code. MemSlot aims to remove that work.

**In scope:** memory modules that sit in or beside a model.

**Out of scope:** text notes, vector databases, agent memory managers, and editing a model's own weights (see [EasyEdit](https://arxiv.org/abs/2308.07269) for the last).

## Planned interface

```python
from memslot import Memory

memory = Memory.from_pretrained("your-org/medical-engram")
memory.check(model)       # stops if the memory does not fit
memory.attach(model)
memory.update(new_text)   # only for methods with a writer
memory.detach(model)
```

Every method will support attach, detach, save and load. Methods with a writer will also support update.

## Design

A memory is described by up to five parts. Only the memory state is required; each method declares which others it has.

| Part | Required | What it does |
| --- | --- | --- |
| Memory state | Yes | Holds the knowledge: a cache, a table, tokens or a model |
| Addressing | No | Finds the right entry, for example by hashing tokens |
| Reader | No | Turns stored entries into something the model can use |
| Writer | No | Updates the memory after training |
| Router | No | Chooses or mixes several memories |

## Sharing memories

Memories will be stored on the Hugging Face Hub, following the sharing approach established by [AdapterHub](https://arxiv.org/abs/2007.07779). Each comes with a memory card listing its type, parts, training data, licence, tokenizer and test results. The card also states how far the memory can be reused:

- **One model:** works only with the model it was made for.
- **Same architecture:** works with models that share the needed structure.
- **Portable:** works across models, sometimes after fitting a new reader.

For lookup tables, our [reuse study](https://arxiv.org/abs/2608.17050) shows that sharing a table across models depends on how well the reader fits the new model.

## Roadmap to v0.1

- [ ] Specification
- [ ] Core library
- [ ] [Engram](https://arxiv.org/abs/2601.07372) tables, separate readers and the [MemoryAthena](https://arxiv.org/abs/2609.25853) router
- [ ] One latent and one test-time method
- [ ] Hub sharing, memory cards and a first set of trained memories
- [ ] Documentation and benchmark

Methods will be checked against their original code, and memories compared with both no memory and text retrieval.

## Related projects

| Project | What it unifies | What MemSlot aims to add |
| --- | --- | --- |
| [engram-peft](https://github.com/QingGo/engram-peft) | Training, loading and sharing Engram-style tables | Families beyond lookup tables |
| [MemEngine](https://arxiv.org/abs/2505.02099) | Memory models for LLM agents | Memory inside or beside the model itself |
| [MemFactory](https://arxiv.org/abs/2603.29493) | Training agents to manage memory | Shareable trained memories |
| [MemOS](https://arxiv.org/abs/2507.03724) | Text, activation and parameter memory in one system | A light library focused on methods and reuse |

For a wider view of the field, see this [survey of memory in LLMs](https://arxiv.org/abs/2607.25380).

## Community

Want to help shape MemSlot? [Join us on Discord](https://discord.gg/gWV8gN86YE) as a community contributor.

## License

See [LICENSE](LICENSE).
