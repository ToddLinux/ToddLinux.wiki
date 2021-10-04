* clone repository

* [[install prerequisites|Install-Prerequisites]]

* [[create lfs partition|Create-LFS-partition]]

* [[add build user|Add-build-user]]

* execute `sign_lfs.py`

* execute `host/check_req/check_requirements.py`, install any missing packages and create required sym links

* execute `host/fetch_sources/fetch_sources.py`

* execute `host/cross_tools/build.py`

* execute `chroot_env/prepare_chroot.py`

* execute `chroot_env/tmp_tools/run_tool_scripts.py`

...

`clean.py` can be used to cleanly remove specific created files and applied changes