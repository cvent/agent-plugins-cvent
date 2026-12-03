# Chart.js 4.4.1 Reference

## Script Tag (Required)

Always use the UMD build (`chart.umd.min.js`) with Subresource Integrity (SRI). Do not modify the `src` or `integrity` attributes, and do not switch to `chart.min.js` (which is an ES module and fails in standard `<script>` tags).

```html
<script
  src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"
  integrity="sha512-CQBWl4fJHWbryGE+Pc7UAxWMUMNMWzWxF4SQo9CgkJIN1kx6djDQZjh3Y8SZ1d+6I+1zze6Z7kHXO7q3UyZAWw=="
  crossorigin="anonymous"
  referrerpolicy="no-referrer"></script>
```

## Minimal HTML Boilerplate

Use this responsive container pattern so charts resize cleanly without infinite height loops:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chart</title>
  <script
    src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"
    integrity="sha512-CQBWl4fJHWbryGE+Pc7UAxWMUMNMWzWxF4SQo9CgkJIN1kx6djDQZjh3Y8SZ1d+6I+1zze6Z7kHXO7q3UyZAWw=="
    crossorigin="anonymous"
    referrerpolicy="no-referrer"></script>
  <style>
    .chart-wrapper {
      position: relative;
      width: 100%;
      max-width: 720px;
      height: 360px;
    }
  </style>
</head>
<body>
  <div class="chart-wrapper">
    <canvas id="myChart" role="img" aria-label="Data visualization chart"></canvas>
  </div>

  <script>
    if (typeof Chart === 'undefined') {
      console.error('Chart.js failed to load (check network or SRI hash).');
    } else {
      const ctx = document.getElementById('myChart');
      new Chart(ctx, {
        type: 'bar',
        data: {
          labels: ['Q1', 'Q2', 'Q3', 'Q4'],
          datasets: [{
            label: 'Revenue ($k)',
            data: [12, 19, 15, 25],
            backgroundColor: 'rgba(59, 130, 246, 0.7)',
            borderColor: 'rgb(59, 130, 246)',
            borderWidth: 1
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          scales: {
            y: { beginAtZero: true }
          }
        }
      });
    }
  </script>
</body>
</html>
```

## Implementation Rules

* **Responsive sizing:** Always wrap `<canvas>` in a container with `position: relative` and an explicit height, and set `maintainAspectRatio: false` in `options`.
* **Guard against load failures:** Check `typeof Chart === 'undefined'` before instantiating `new Chart(...)` in case a strict Content Security Policy (CSP) blocks the CDN.
* **Accessibility:** Include `role="img"` and a descriptive `aria-label` on every `<canvas>` element.
* **Cleanup on re-render:** If updating an existing chart dynamically, call `existingChart.destroy()` before creating a new `Chart` instance on the same canvas.
