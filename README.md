# lighthouse-role

Ansible role for installing and configuring Lighthouse with nginx.

## Requirements

- Debian/Ubuntu
- Ansible 2.14+

## Role Variables

| Variable | Default | Description |
|---|---|---|
| lighthouse_nginx_port | 80 | Nginx port |
| lighthouse_dir | /opt/lighthouse | Lighthouse directory |
| lighthouse_repo | https://github.com/VKCOM/lighthouse.git | Repository URL |

## Example Playbook

```yaml
- hosts: lighthouse
  roles:
    - lighthouse-role
```

## Author

ppg
