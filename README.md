# Bulk Downloader for Reddit
Download Reddit Posts.

## Requirements
No additional requirements.

## Role Variables
Settings have been throughly documented for usage.

[defaults/main.yml](https://github.com/r-pufky/ansible_bdfr/blob/main/defaults/main/main.yml).

## Dependencies
N/A

## Example Playbook
host_vars/bdfr.example.com/vars/bdfr.yml
``` yaml
bdfr_instance:
  example_clone_user_submissions:
    authenticate:  false
    period:        'weekly'
    download_dest: '/data/downloads/user_submissions'
    download_mode: 'clone'
    options:
      file_scheme:     '{POSTID}'
      folder_scheme:   '{REDDITOR}/{DATE}-{SUBREDDIT}'
      format:          'json'
      make_hard_links: true
      no_dupes:        true
      search_existing: true
      sort:            'new'
      submitted:       true
      time:            'all'
      verbose:         1
      user:
        - 'example_user_1'
        - 'example_user_2'
  example_clone_personal_saved_posts:
    authenticate:  true
    period:        'weekly'
    download_dest: '/data/downloads/personal_saved'
    download_mode: 'clone'
    options:
      file_scheme:     '{POSTID}'
      folder_scheme:   '{REDDITOR}/{DATE}-{SUBREDDIT}'
      format:          'json'
      make_hard_links: true
      no_dupes:        true
      search_existing: true
      sort:            'new'
      saved:           true
      time:            'all'
      verbose:         1
```

site.yml
``` yaml
- name:   'bdfr server'
  hosts:  'bdfr.example.com'
  become: true
  roles:
     - 'r_pufky.bdfr'
```

## Issues
Create a bug and provide as much information as possible.

Associate pull requests with a submitted bug.

## License
[AGPL-3.0 License](https://github.com/r-pufky/ansible_bdfr/blob/main/LICENSE)

## Author Information
https://github.com/r-pufky
https://keys.openpgp.org/vks/v1/by-fingerprint/466EEC2B67516C7117C85CE3A0BC35D16698BAB9
