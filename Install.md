`python virtual environment = pve
For python packages and `pve` creation 
- i am using `pipenv`
- you can create your `pve` any way you want - the required packages are in `xxx/req/py/base.in`
 
be in the folder with `Pipfile`
- run `pipenv install` 
  - to create `pve` with packages defined in Pipfile
- run `pipenv install -r req/py/base.in`
  - to recreate `pve` 
  - update Pipfile with packages defined one per line in `requirements` text file

# Dependencies

## Programs

### apt ready
- [picamera](https://picamera.readthedocs.io/en/release-1.10/install3.html)
```
sudo apt install python3-picamera
```

### to compile

- [opecnv3.x with python3 bindings](install-opencv)

## Python packages

- `pipenv`: managing python environments and pip packages