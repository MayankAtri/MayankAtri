# Mayank Atri

**Forward Deployed Engineer · Full-Stack & AI**

I build software that fits into existing workflows. My projects range from a Node.js SDK that gives developers control over feature releases to a tool that turns prescription images into structured data for review. I work across the stack, from React interfaces and TypeScript APIs to deployment and monitoring.

## FlagPilot

I wanted to turn features on and off without redeploying a Node.js backend. I built a dashboard for managing rollouts and an SDK that checks flags locally using cached settings.

Two questions shaped the design.

- **Does every check need a network call?** In an automated test, the SDK ran 10,000 checks after setup with zero additional network requests.
- **Can a rollout grow without taking access away?** In a simulation with 100,000 users, everyone in the first 10% kept access when the rollout expanded to 20%.

[Explore the dashboard](https://flagpilot-ecru.vercel.app/) · [Read the code](https://github.com/MayankAtri/FlagPilot) · [View the Node.js SDK on npm](https://www.npmjs.com/package/@mayankatri/node)

## More projects

| Project | Engineering focus |
| --- | --- |
| [PulseGuard](https://github.com/MayankAtri/Pulse-Guard-) | API monitoring with Redis and BullMQ. Three failed checks open an incident, and two successful checks close it. |
| [WorldFlightSim](https://github.com/MayankAtri/arcade-flight-simulator) | A browser flight simulator that runs physics at 60 Hz independently of the rendering frame rate. [Fly the demo](https://arcade-flight-simulator.vercel.app/) |
| [HealNet](https://github.com/MayankAtri/Heal-Net) | An educational demo that uses Gemini Vision to extract medicine names, dosages and timing from prescription images for review. [Try the demo](https://heal-net-two.vercel.app/) |

I’m open to forward deployed, full-stack and backend engineering roles. [Connect on LinkedIn](https://www.linkedin.com/in/mayank-atri-b61595302/)
