
# Ansible Network Automation for OSPF Multi Area

## 1. Project Overview
Implementasi Network Automation menggunakan Ansible
untuk mengotomatisasi konfigurasi dan validasi OSPF
Multi Area pada router MikroTik CHR.

## 2. Research Environment
- Network Simulator: GNS3
- Router: MikroTik CHR
- RouterOS: 7.22.1
- Automation Controller: Ubuntu
- Automation Tool: Ansible
- Connection: SSH Key Authentication
- Network Protocol: OSPF Multi Area

## 3. Network Topology
The topology consists of five MikroTik CHR routers:
- Office
- Gudang
- Mess
- Maintank
- Mainshop

## 4. Repository Structure
Explain the purpose of each directory and file.

## 5. Requirements
- Ubuntu Linux
- Ansible
- community.routeros collection
- GNS3
- MikroTik CHR

## 6. Installation

Install Ansible:
pip install ansible

Install RouterOS collection:
ansible-galaxy collection install community.routeros

## 7. Configuration
1. Configure inventory.
2. Configure group variables.
3. Configure SSH authentication.
4. Verify router connectivity.

## 8. Running the Playbook

ansible-playbook -i inventory/routers.ini \
playbooks/ospf-multi-area.yml

## 9. Testing
- Ansible Connectivity
- OSPF Configuration Validation
- Configuration Consistency
- Idempotency
- Failure and Recovery
- Configuration Benchmark

## 10. Research Results
Include verified experimental results.

## 11. Limitations
The implementation was evaluated using five
virtual MikroTik CHR routers in GNS3.

## 12. Author
Ahmad Wildan Akhyar
Universitas Pembangunan Jaya
