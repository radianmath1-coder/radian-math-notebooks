# Picture files of the Deep Learning lessons

The notebooks load these files through `https://radianmath.com/data/...`, which forwards to this folder. Each file is a NumPy archive (`np.load`).

| File | Contents | Source | License |
|---|---|---|---|
| `fashion.npz` | Fashion-MNIST: 70,000 gray pictures of clothes, 28 x 28, in 10 classes. Repacked into one file, pictures unchanged. | [zalandoresearch/fashion-mnist](https://github.com/zalandoresearch/fashion-mnist), © 2017 Zalando SE | MIT, text below |
| `eurosat-small.npz` | 5,000 color satellite pictures, 64 x 64: 500 of each of the 10 classes of EuroSAT (RGB), chosen at random and mixed. | P. Helber and others, [doi:10.5281/zenodo.7711810](https://doi.org/10.5281/zenodo.7711810); contains Copernicus Sentinel data | MIT, text below |
| `kmnist.npz` | KMNIST: 70,000 gray pictures of 10 handwritten Japanese characters, 28 x 28. Repacked into one file, pictures unchanged. | *KMNIST Dataset* (created by CODH), adapted from *Kuzushiji Dataset* (created by NIJL and others), [doi:10.20676/00000341](https://doi.org/10.20676/00000341) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |

## License of Fashion-MNIST

The MIT License (MIT) Copyright © 2017 Zalando SE, https://tech.zalando.com

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


## License of EuroSAT

MIT License

Copyright (c) 2023 Patrick Helber

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
