<div align="center">
    <p align="center">
        <a href="https://nats.io/">
          <img width="15%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/nats_logo.png" />
        </a>
    </p>

```mermaid
flowchart TD
    A["Does your application need communication between services?"]

    A -->|No| B["Do Not Use NATS"]
    A -->|Yes| C{"Communication pattern?"}

    C -->|Simple synchronous API| D["HTTP / gRPC"]
    C -->|Asynchronous messaging| E{"Need message persistence?"}

    E -->|No| F{"Need low-latency communication?"}
    F -->|Yes| G["Core NATS"]
    F -->|No| H["Evaluate Simpler Alternatives"]

    E -->|Yes| I{"Need message replay or recovery?"}
    I -->|Yes| J{"Long-term event retention?"}
    I -->|No| K["NATS JetStream"]

    J -->|Yes| L["Evaluate Apache Kafka"]
    J -->|No| K

    C -->|Background jobs| M{"Complex message routing?"}
    M -->|Yes| N["RabbitMQ"]
    M -->|No| O["NATS JetStream Work Queue"]

    C -->|Real-time events| P{"Can messages be lost?"}
    P -->|Yes| G
    P -->|No| K

    C -->|Edge / IoT| Q{"Distributed locations?"}
    Q -->|Yes| R["NATS with Leaf Nodes"]
    Q -->|No| S["NATS or MQTT Broker"]

    classDef start fill:#263238,color:#fff,stroke:#455A64,stroke-width:3px
    classDef decision fill:#FFF3E0,color:#E65100,stroke:#FB8C00,stroke-width:2px
    classDef nats fill:#E8F5E9,color:#1B5E20,stroke:#43A047,stroke-width:2px
    classDef alternative fill:#E3F2FD,color:#0D47A1,stroke:#1976D2,stroke-width:2px

    class A start
    class C,E,F,I,J,M,P,Q decision
    class G,K,O,R,S nats
    class B,D,H,L,N alternative
```

# **`Awesome`** [NATS](https://wikipedia.org/wiki/NATS_Messaging) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]()
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/NATS_io/)
<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
timeline
    title NATS Messaging System Evolution (2010-2026)

    2010 : NATS Created
         : Derek Collison
         : Initial Ruby implementation
         : Cloud Foundry messaging
         : Lightweight publish-subscribe

    2011 : Early NATS Development
         : Queue groups
         : Automatic unsubscribe
         : Subscription management

    2012 : NATS Go Implementation
         : Go-based messaging server
         : Improved deployment simplicity
         : Lightweight server architecture

    2013 : NATS Ecosystem Expansion
         : Client library development
         : Distributed application messaging

    2015 : Cloud-Native Messaging
         : Microservice communication
         : Lightweight messaging infrastructure

    2016 : NATS Streaming
         : STAN messaging layer
         : Message persistence
         : Durable subscriptions

    2018 : CNCF Incubation
         : Cloud Native Computing Foundation
         : Open-source governance
         : Growing cloud-native adoption

    2019 : NATS 2.0
         : Decentralized security
         : Accounts and permissions
         : Superclusters
         : Leaf nodes

    2020 : JetStream Development
         : Native persistence architecture
         : Stream storage
         : Message replay

    2021 : NATS 2.2
         : JetStream generally available
         : Native MQTT support
         : WebSocket connectivity
         : At-least-once delivery

    2022 : NATS 2.9
         : JetStream improvements
         : Streaming reliability
         : Performance enhancements

    2023 : NATS 2.10
         : Server and JetStream improvements
         : Operational enhancements

    2024 : NATS Ecosystem Development
         : Cloud and edge messaging
         : Streaming operations
         : Security and performance updates

    2025 : NATS 2.11 and 2.12
         : JetStream enhancements
         : Distributed consumer improvements
         : Messaging performance

    2026 : NATS 2.15
         : Continued messaging development
         : JetStream improvements
         : CNCF graduation
         : Cloud and edge integration
```
## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

##
### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-nats/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-nats-)
