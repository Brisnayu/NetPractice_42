# NetPractice

*This project has been created as part of the 42 curriculum by <bpaez-mo>.*

## Description

NetPractice is a networking training project from the 42 curriculum.
The goal of the project is to understand how TCP/IP addressing and routing work by solving practical network configuration exercises.

The project includes 10 levels where the student must configure IP addresses, subnet masks, and gateways correctly so that devices can communicate across the network.

## Instructions

### Run the project

Extract the project files and run:

```bash
./run.sh
```

If it does not work:

```bash
python3 -m http.server 49242
```

Then open:

```txt
http://localhost:49242
```

in your browser.

*Note: On some Linux systems, you may need to grant execution permissions to the script before running it:*
```bash
chmod +x run.sh
```

### Training

* Enter your 42 login in the interface
* Complete all 10 levels
* Export each configuration using the "Get my config" button

### Submission

The repository must contain:

* 10 exported configuration files (one per level)
* README.md

All files must be placed at the root of the repository.

## Resources

* [Fran Byte NetPractice Guide](https://42-fran-byte-f94097.gitlab.io/docs/netpractice/netpractice/#/top) — Detailed explanations about subnet masks, routing, switches, routers, and level-by-level NetPractice concepts.

* [42 NetPractice Guide](https://42-cursus.gitbook.io/guide/4-rank-04/netpractice) — General overview of the project and networking basics.

AI was used to:

* clarify networking concepts
* explain subnet masks and gateways
