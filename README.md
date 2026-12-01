# 🔷 Quadrilateral Rasterization & 2D Geometric Transformations

> 🇧🇷 [Versão em português](README.pt-BR.md)

A Python project for the *Computer Graphics and AR/VR* course. It implements basic rasterization algorithms, polygon filling and 2D geometric transformations **directly on image pixels**, without using any library function to draw or fill shapes.

The program builds a quadrilateral from four points entered by the user, fills its interior and applies **scaling** and **rotation** relative either to the screen origin or to the shape's centroid.

## 🖼️ Results

| Original | Scaling | Rotation | Scaling + rotation |
|---|---|---|---|
| ![Original](original.png) | ![Scaling](escala.png) | ![Rotation](rotacao.png) | ![Scaling and rotation](escala_e_rotacao.png) |

## ⚙️ What Was Implemented

- **Bresenham's line algorithm** to draw the edges pixel by pixel.
- **Scan-line polygon filling** to fill the quadrilateral's interior.
- **Centroid** calculation of the quadrilateral.
- **Scaling** and **rotation** using transformation formulas, with the pivot at the origin `(0, 0)` or at the centroid.
- Background grid, axes and labeled vertices to make the results easier to read.
- Input validation for coordinates (0–599) and numeric values (dot or comma as decimal separator).

## ▶️ How to Run

```bash
pip install pillow
python main.py
```

Enter the four points, the scale factors, the rotation angle and the pivot. The program saves `original.png`, `escala.png`, `rotacao.png` and `escala_e_rotacao.png`.

> Function and variable names are in Portuguese, as used in the course.

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

Python · Pillow (used only to create and save the image canvas)

## 👥 Team

Ana Clara T. Coser · Beatriz Gabrielly Batista de Almeida · Vinicius Henrique Santos
