Support of sound using pipewire :

```
# Install PortAudio system library
sudo apt-get install -y libportaudio2

# Activate conda environment and reinstall sounddevice with the library available
conda activate test_pipewire
pip install --force-reinstall --no-cache-dir sounddevice
```