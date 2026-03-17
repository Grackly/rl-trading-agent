
# RL Trading Agent

Reinforcement Learning agent for automated financial trading using Deep Q-Networks (DQN) and Proximal Policy Optimization (PPO), implemented in Rust for performance and safety.

## Features
- **DQN and PPO Algorithms**: Implementations of popular RL algorithms for discrete and continuous action spaces.
- **Customizable Trading Environment**: Easily integrate with various financial market simulators.
- **Performance Optimized**: Written in Rust for high-speed execution and low latency.
- **Backtesting Capabilities**: Tools for evaluating agent performance on historical data.

## Build Instructions

```bash
git clone https://github.com/Grackly/rl-trading-agent.git
cd rl-trading-agent
cargo build --release
```

## Usage

```rust
fn main() {
    // Example: Initialize and train a DQN agent
    // let mut agent = DqnAgent::new(...);
    // agent.train(...);
    println!("RL Trading Agent ready.");
}
```

## Contributing

Contributions are welcome! Please see `CONTRIBUTING.md` for details.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.
