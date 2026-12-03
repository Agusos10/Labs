# Windows Containers: Docker Management and Container Hardening

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2019-0078D6?style=for-the-badge&logo=windows&logoColor=white)
**PowerShell** · **Nano Server**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Managed Windows Server containers with Docker and PowerShell, inspected each container's isolated OS, users, groups and networking, and applied security best practices before a container would reach production.

## Environment
| Host | OS | Container image |
|------|----|-----------------|
| MS10 | Windows Server 2019 (1809) | `mcr.microsoft.com/windows/nanoserver:1809` |

## Execution Methodology

### Phase 1: Confirm the Docker host
- Verified **Docker Engine** service = Running; host hostname `MS10`, IP `10.1.16.13`, OS Server 2019 (1809).

### Phase 2: Create and run containers
```powershell
docker images
docker create --name MyFirstContainer mcr.microsoft.com/windows/nanoserver:1809
docker start MyFirstContainer        # exits immediately: no foreground process
docker run -it --name TestContainer mcr.microsoft.com/windows/nanoserver:1809
```
Inside `TestContainer`: `ver`, `ipconfig` (own IP `172.30.124.52`, gateway `172.30.112.1`), `hostname`, `netstat -aon` (TCP 5985 **not** listening). It reached the host and gateway over the default **NAT** network.

### Phase 3: Inspect and manage users/groups
```powershell
docker start TestContainer
docker exec -it TestContainer cmd                               # user: containeruser
  net user                                                       # local users
  net user Administrator                                         # built-in admin: enabled
  net localgroup                                                 # no "Docker Administrators" group
docker exec -it --user ContainerAdministrator TestContainer cmd # elevated session
  net user testuser P@ssword123 /ADD
  net localgroup "Power Users" testuser /add
  net user Administrator P@ssword123 /passwordchg:yes
```

### Phase 4: Data persistence
```powershell
# inside container
md MyFolder & cd MyFolder & echo "test" > test.txt
exit
docker exec -it TestContainer cmd   # MyFolder still present after stop/start
exit
docker stop TestContainer           # stop cleanly to avoid corruption
```


## Finding (RCA)
- **Symptom:** `docker start MyFirstContainer` reported the container but `docker ps -a` immediately showed status **Exited**.
- **Investigation:** The container was created without an interactive session or a long-running process.
- **Root Cause:** A container runs only as long as its main process; with no foreground process, it exits right away.
- **Fix:** Used `docker run -it` to attach an interactive shell (and `docker exec -it` to re-enter), keeping the container alive for inspection.

## Enterprise Remediation
- Keep containers on an **isolated network** until security checks pass; never attach an unvetted container to production.
- Treat each container as its own system: set strong passwords, remove or disable unneeded built-in accounts, and apply least privilege (avoid running everything as ContainerAdministrator).
- Pin image **tags** (`:1809`) and pull from trusted registries; scan images for vulnerabilities before deployment.
- A stopped container keeps its filesystem but `docker rm` destroys it; use named volumes for data that must survive, and plan backups.

## Lessons Learned
- Containers have independent OS, hostname, users, groups and networking from the host, so host hardening does not cover them.
- Containers persist filesystem changes across stop/start but not across removal; persistence design is a security and recovery concern.

## Skills & Technologies
Containers, Docker, Windows Server Containers, Nano Server, PowerShell, Container Isolation, NAT Networking, Least Privilege, Image Tagging, Container Hardening, Windows Server 2019
