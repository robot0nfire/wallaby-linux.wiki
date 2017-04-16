**Recommended OS:** Debian 8

```
wget https://raw.githubusercontent.com/gumstix/meta-gumstix-extras/dizzy/scripts/mk2partsd
chmod +x mk2partsd
sudo ./mk2partsd /dev/<sd-card>

mkdir images
mkdir debian

cd images
mkdir angstrom
cd angstrom
```