# Create website files and zip them for the user

import os
import zipfile
from shutil import copyfile

# Paths
base_path = "/mnt/data"
website_folder = os.path.join(base_path, "website")
os.makedirs(website_folder, exist_ok=True)

# HTML content (final version with logo.png)
html_content = """
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Besteatehub.rv</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; }
    body {
      font-family: 'Poppins', sans-serif;
      margin: 0;
      background: linear-gradient(135deg, #1f1c2c, #928dab);
      color: #333;
    }
    header {
      text-align: center;
      padding: 25px;
      font-size: 28px;
      font-weight: 600;
      color: white;
      letter-spacing: 1px;
    }
    .logo {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      background: white;
      padding: 5px;
      margin-bottom: 10px;
    }
    .tagline {
      text-align: center;
      color: #f1f1f1;
      margin-bottom: 20px;
      font-weight: 300;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 25px;
      padding: 20px;
      max-width: 1100px;
      margin: auto;
    }
    .product {
      background: white;
      padding: 15px;
      border-radius: 15px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      transition: transform 0.3s ease;
    }
    .product:hover {
      transform: translateY(-8px);
    }
    .product img {
      width: 100%;
      border-radius: 12px;
    }
    .product h3 {
      margin: 10px 0 5px;
      font-size: 18px;
    }
    .price {
      font-size: 16px;
      font-weight: 600;
      color: #111;
      margin-bottom: 10px;
    }
    .btn {
      display: inline-block;
      width: 100%;
      padding: 10px;
      background: #25D366;
      color: white;
      text-decoration: none;
      border-radius: 8px;
      font-weight: 500;
    }
    footer {
      text-align: center;
      padding: 20px;
      margin-top: 30px;
      background: rgba(0,0,0,

