<a href="https://hartforge.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/patrickhere/patrickhere/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/patrickhere/patrickhere/main/assets/banner-light.svg" alt="patrick hart: homelab, tools and agents" width="100%">
  </picture>
</a>

i build things that run on my own hardware and write down how they work. burner is the one i'd show first, then the agents that help me run the rest.

### burner

[burner](https://github.com/patrickhere/burner) gives you throwaway linux VMs on your own hardware. a fresh firecracker microVM boots in a second or two, runs your command, and is deleted. nothing from the host is inside. rust, apache-2.0.

```text
$ burner run -- 'uname -a'
$ burner shell --img debian
```

### more

| project | what it is |
| --- | --- |
| [agentic ops](https://hartforge.com/ai/) | paimon plans and runs my infra, marbas builds. i read every diff, and nothing destructive runs without a yes. |
| [homebeat](https://github.com/patrickhere/homebeat) | a small rust agent for family computers, reporting to my support page. |
| [keysmith](https://github.com/patrickhere/keysmith) | programs yubikey otp slots so a touch types a login. windows, macos and linux. |
| [cinder works](https://github.com/cinderworks-mc) | minecraft mods and a modpack for neoforge 1.21.1: plinthworks, nullspace and the foundry. |

```text
-> hartforge.com/writing        tils and writeups
-> hartforge.com/now            what i'm on right now
-> hartforge.com/architecture   how the forge is built
```
