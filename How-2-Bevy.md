# How 2 Bevy

Bevy is a tricky engine to work with because it doesn't have the creature comforts of something such as Unity or Godot. There is no editor at the time of writing (although one is being worked on), and users are expected to figure more out on their own.

The advantage Bevy offers is the ability to script in the same language the engine is written in, Rust, alongside having a strong ECS paradigm built into the engine's core. Rust itself brings many advantages over something such as C++, and the more stripped-down development style with Bevy would be similar to making a game with a multimedia library like SDL or SFML.

## Prerequisites

1. First, install [The Rust Language](https://rust-lang.org/tools/install/) on your machine. Pay attention to any developer dependencies, if needed.
2. Rust has two very handy extensions, rust-analyzer and code-lldb. I recommend installing the [Zed Editor](https://zed.dev/download) as it will automatically download and install both of these. Otherwise they can be installed through the VSCode marketplace.
3. **Knowledge**
    - Some Rust knowledge is needed to work with Bevy
    - There are excellent learning resources [here](https://rust-lang.org/learn/)
    - I recommend reading through the Rust book and doing the Rustlings exercises alongside it, with Rust by Example saved as a programming reference.

## Learning with Bevy

As it is a newer engine, Bevy doesn't have the trove of YouTube videos and written tutorials that other engines have. You may ask, "then how am I supposed to learn how to use Bevy?"

1. Start with the [Bevy Quickstart](https://bevy.org/learn/quick-start/introduction/). It documents the basics of the engine and provides enough context to get started.
2. Bevy offers the [Bevy Examples](https://bevy.org/examples/). These are a variety of common game dev related scenarios written out in Bevy for reference. It is the primary reference for how something should be done in Bevy.
3. [Docs.rs](https://docs.rs/bevy/latest/bevy/) is another source of information for Bevy. While programming, if you hover over an engine item like a Camera3d, the rust-analyzer will bring up a tooltip containing the auto-generated documentation for the Bevy crate. This can also be accessed online, giving insight into the engine and how to use the various components.

### A couple things to note

- There is a [Bevy Book](https://github.com/bevyengine/bevy-website/tree/main/content/learn/book) under active development in the bevy-website repo. The website is laid out using the Zola SSG, but the information can be accessed in the .md files on GitHub just fine. Do note that the _index.md files might also contain content if a section feels small or incomplete.
- **bsn!** was introduced in Bevy 0.19, and there is a gap in that some examples use it, while others do not. The bsn macro is simply a layer over the standard ecs command macro, designed to make it easier to build large scenes with less boilerplate. For the purpose of this repo, we are aiming to build our scenes using as much bsn! as possible, as it is cleaner to work with.


