<script setup lang="ts">
import { ref, onMounted, watch, nextTick } from 'vue';
import { useFEAStore } from '../store/fea';

const store = useFEAStore();
const canvas = ref<HTMLCanvasElement>();

let offsetX = 50;
let offsetY = 50;
let scale = 1;
let isDragging = false;
let lastMouse = { x: 0, y: 0 };

function worldToScreen(x: number, y: number): [number, number] {
  return [x * scale + offsetX, y * scale + offsetY];
}

function screenToWorld(sx: number, sy: number): [number, number] {
  return [(sx - offsetX) / scale, (sy - offsetY) / scale];
}

function draw() {
  const ctx = canvas.value?.getContext('2d');
  if (!ctx) return;

  const W = canvas.value!.width;
  const H = canvas.value!.height;

  ctx.clearRect(0, 0, W, H);
  ctx.fillStyle = '#0f172a';
  ctx.fillRect(0, 0, W, H);

  const { nodes, elements, loads } = store.model;
  if (nodes.length === 0) {
    ctx.fillStyle = '#94a3b8';
    ctx.font = '14px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('选择一个预设模型开始分析', W / 2, H / 2);
    return;
  }

  // Auto-scale to fit
  let minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
  for (const n of nodes) {
    minX = Math.min(minX, n.x);
    maxX = Math.max(maxX, n.x);
    minY = Math.min(minY, n.y);
    maxY = Math.max(maxY, n.y);
  }
  const worldW = maxX - minX || 1;
  const worldH = maxY - minY || 1;
  const margin = 60;
  const fitScale = Math.min((W - margin * 2) / worldW, (H - margin * 2) / worldH);

  // Use auto scale only if no manual zoom
  const drawScale = fitScale * scale;
  const drawOffsetX = margin - minX * drawScale + (W - margin * 2 - worldW * drawScale) / 2;
  const drawOffsetY = margin - minY * drawScale + (H - margin * 2 - worldH * drawScale) / 2;

  function toScreen(x: number, y: number): [number, number] {
    return [x * drawScale + drawOffsetX, y * drawScale + drawOffsetY];
  }

  // Draw elements with heatmap colors
  for (const el of elements) {
    const n1 = nodes.find((n) => n.id === el.nodeIds[0]);
    const n2 = nodes.find((n) => n.id === el.nodeIds[1]);
    if (!n1 || !n2) continue;

    const [x1, y1] = toScreen(n1.x, n1.y);
    const [x2, y2] = toScreen(n2.x, n2.y);
    const color = store.elementColors.get(el.id) || '#6b7280';
    const isSelected = store.selectedElement === el.id;

    ctx.beginPath();
    ctx.moveTo(x1, y1);
    ctx.lineTo(x2, y2);
    ctx.strokeStyle = color;
    ctx.lineWidth = isSelected ? 4 : 2.5;
    ctx.stroke();

    if (isSelected) {
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 1;
      ctx.setLineDash([4, 3]);
      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.stroke();
      ctx.setLineDash([]);
    }
  }

  // Draw deformed mesh
  if (store.showDeformed && store.result) {
    ctx.setLineDash([5, 3]);
    for (const el of elements) {
      const n1 = nodes.find((n) => n.id === el.nodeIds[0]);
      const n2 = nodes.find((n) => n.id === el.nodeIds[1]);
      if (!n1 || !n2) continue;

      const s = store.deformationScale;
      const [x1, y1] = toScreen(n1.x + n1.displacementX * s, n1.y + n1.displacementY * s);
      const [x2, y2] = toScreen(n2.x + n2.displacementX * s, n2.y + n2.displacementY * s);

      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.strokeStyle = 'rgba(251,191,36,0.5)';
      ctx.lineWidth = 1.5;
      ctx.stroke();
    }
    ctx.setLineDash([]);
  }

  // Draw nodes
  for (const node of nodes) {
    const [x, y] = toScreen(node.x, node.y);
    const isFixed = node.fixedX || node.fixedY;
    const isSelectedNode = store.selectedNode === node.id;

    if (isFixed) {
      // Glow effect
      ctx.save();
      ctx.shadowColor = '#f97316';
      ctx.shadowBlur = 15;

      // Large base triangle
      ctx.beginPath();
      ctx.moveTo(x, y - 14);
      ctx.lineTo(x - 12, y + 8);
      ctx.lineTo(x + 12, y + 8);
      ctx.closePath();
      ctx.fillStyle = '#fb923c';
      ctx.fill();
      ctx.shadowBlur = 0;
      ctx.strokeStyle = '#c2410c';
      ctx.lineWidth = 2;
      ctx.stroke();

      // Inner triangle for depth
      ctx.beginPath();
      ctx.moveTo(x, y - 8);
      ctx.lineTo(x - 7, y + 5);
      ctx.lineTo(x + 7, y + 5);
      ctx.closePath();
      ctx.fillStyle = '#f97316';
      ctx.fill();

      ctx.restore();

      // Constraint direction markers
      const markerSize = 5;
      const markerOffset = 16;

      if (node.fixedX) {
        // X constraint: horizontal bar at left
        ctx.fillStyle = '#dc2626';
        ctx.strokeStyle = '#7f1d1d';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.rect(x - markerOffset - markerSize, y - markerSize / 2, markerSize * 2, markerSize);
        ctx.fill();
        ctx.stroke();
        // Arrow pointing right (locked X)
        ctx.fillStyle = '#fca5a5';
        ctx.beginPath();
        ctx.moveTo(x - markerOffset + markerSize + 2, y - 3);
        ctx.lineTo(x - markerOffset + markerSize + 6, y);
        ctx.lineTo(x - markerOffset + markerSize + 2, y + 3);
        ctx.closePath();
        ctx.fill();
      }

      if (node.fixedY) {
        // Y constraint: vertical bar at bottom
        ctx.fillStyle = '#16a34a';
        ctx.strokeStyle = '#14532d';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.rect(x - markerSize / 2, y + markerOffset, markerSize, markerSize * 2);
        ctx.fill();
        ctx.stroke();
        // Arrow pointing up (locked Y)
        ctx.fillStyle = '#86efac';
        ctx.beginPath();
        ctx.moveTo(x - 3, y + markerOffset - 2);
        ctx.lineTo(x, y + markerOffset - 6);
        ctx.lineTo(x + 3, y + markerOffset - 2);
        ctx.closePath();
        ctx.fill();
      }

      // Hatching pattern below (more prominent)
      ctx.strokeStyle = '#ea580c';
      ctx.lineWidth = 1.5;
      for (let i = -14; i <= 14; i += 4) {
        ctx.beginPath();
        ctx.moveTo(x + i, y + 9);
        ctx.lineTo(x + i - 5, y + 16);
        ctx.stroke();
      }

      // "FIX" label
      ctx.fillStyle = '#fed7aa';
      ctx.font = 'bold 9px sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('FIX', x, y - 18);

    } else {
      // Free node
      const r = isSelectedNode ? 7 : 5;
      if (isSelectedNode) {
        ctx.save();
        ctx.shadowColor = '#38bdf8';
        ctx.shadowBlur = 12;
      }
      ctx.beginPath();
      ctx.arc(x, y, r, 0, Math.PI * 2);
      ctx.fillStyle = isSelectedNode ? '#38bdf8' : '#e2e8f0';
      ctx.fill();
      ctx.strokeStyle = isSelectedNode ? '#0ea5e9' : '#64748b';
      ctx.lineWidth = isSelectedNode ? 2.5 : 1.5;
      ctx.stroke();
      if (isSelectedNode) ctx.restore();
    }

    // Node ID label for selected or fixed nodes
    if (isSelectedNode || isFixed) {
      ctx.fillStyle = isFixed ? '#fed7aa' : '#7dd3fc';
      ctx.font = '10px monospace';
      ctx.textAlign = 'center';
      ctx.fillText(`#${node.id}`, x, y - (isFixed ? 28 : 12));
    }
  }

  // Draw load arrows
  for (const load of loads) {
    const node = nodes.find((n) => n.id === load.nodeId);
    if (!node) continue;
    const [x, y] = toScreen(node.x, node.y);

    const mag = Math.sqrt(load.fx ** 2 + load.fy ** 2);
    if (mag === 0) continue;

    const arrowLen = 30;
    const dx = (load.fx / mag) * arrowLen;
    const dy = (load.fy / mag) * arrowLen;

    // Arrow line
    ctx.beginPath();
    ctx.moveTo(x - dx, y - dy);
    ctx.lineTo(x, y);
    ctx.strokeStyle = '#ef4444';
    ctx.lineWidth = 2.5;
    ctx.stroke();

    // Arrow head
    const headLen = 8;
    const angle = Math.atan2(dy, dx);
    ctx.beginPath();
    ctx.moveTo(x, y);
    ctx.lineTo(x - headLen * Math.cos(angle - 0.4), y - headLen * Math.sin(angle - 0.4));
    ctx.moveTo(x, y);
    ctx.lineTo(x - headLen * Math.cos(angle + 0.4), y - headLen * Math.sin(angle + 0.4));
    ctx.strokeStyle = '#ef4444';
    ctx.lineWidth = 2;
    ctx.stroke();

    // Label
    ctx.fillStyle = '#fca5a5';
    ctx.font = '10px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(`${(mag / 1000).toFixed(1)}kN`, x - dx / 2, y - dy / 2 - 6);
  }

  // Draw color legend bar
  const legendX = W - 40;
  const legendY = 30;
  const legendH = H - 60;
  const legendW = 15;

  const gradient = ctx.createLinearGradient(0, legendY, 0, legendY + legendH);
  gradient.addColorStop(0, 'rgb(255,0,0)');
  gradient.addColorStop(0.25, 'rgb(255,255,0)');
  gradient.addColorStop(0.5, 'rgb(0,255,0)');
  gradient.addColorStop(0.75, 'rgb(0,255,255)');
  gradient.addColorStop(1, 'rgb(0,0,128)');

  ctx.fillStyle = gradient;
  ctx.fillRect(legendX, legendY, legendW, legendH);
  ctx.strokeStyle = '#475569';
  ctx.lineWidth = 1;
  ctx.strokeRect(legendX, legendY, legendW, legendH);

  // Legend labels
  ctx.fillStyle = '#94a3b8';
  ctx.font = '10px sans-serif';
  ctx.textAlign = 'left';

  let maxVal = 0, minVal = 0;
  if (store.result) {
    switch (store.heatmapMode) {
      case 'stress':
        maxVal = Math.max(...store.result.stresses.map(Math.abs));
        break;
      case 'strain':
        maxVal = Math.max(...store.result.strains.map(Math.abs));
        break;
      case 'force':
        maxVal = Math.max(...elements.map((e) => Math.abs(e.force)));
        break;
    }
  }

  const unit = store.heatmapMode === 'stress' ? 'MPa' :
    store.heatmapMode === 'strain' ? '%' : 'kN';

  ctx.textAlign = 'right';
  ctx.fillText(`${maxVal.toExponential(1)} ${unit}`, legendX - 4, legendY + 8);
  ctx.fillText('0', legendX - 4, legendY + legendH);

  // Mode label
  ctx.save();
  ctx.translate(legendX + legendW + 10, legendY + legendH / 2);
  ctx.rotate(-Math.PI / 2);
  ctx.textAlign = 'center';
  ctx.fillStyle = '#64748b';
  ctx.font = '11px sans-serif';
  ctx.fillText(store.heatmapMode.toUpperCase(), 0, 0);
  ctx.restore();
}

function handleMouseDown(e: MouseEvent) {
  isDragging = true;
  lastMouse = { x: e.clientX, y: e.clientY };
}

function handleMouseMove(e: MouseEvent) {
  if (!isDragging) return;
  offsetX += e.clientX - lastMouse.x;
  offsetY += e.clientY - lastMouse.y;
  lastMouse = { x: e.clientX, y: e.clientY };
  draw();
}

function handleMouseUp() {
  isDragging = false;
}

function handleWheel(e: WheelEvent) {
  e.preventDefault();
  const factor = e.deltaY > 0 ? 0.9 : 1.1;
  scale *= factor;
  scale = Math.max(0.1, Math.min(10, scale));
  draw();
}

function handleClick(e: MouseEvent) {
  const rect = canvas.value!.getBoundingClientRect();
  const scaleX = canvas.value!.width / rect.width;
  const scaleY = canvas.value!.height / rect.height;
  const mx = (e.clientX - rect.left) * scaleX;
  const my = (e.clientY - rect.top) * scaleY;

  const { nodes, elements } = store.model;
  let minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
  for (const n of nodes) {
    minX = Math.min(minX, n.x);
    maxX = Math.max(maxX, n.x);
    minY = Math.min(minY, n.y);
    maxY = Math.max(maxY, n.y);
  }
  const worldW = maxX - minX || 1;
  const worldH = maxY - minY || 1;
  const W = canvas.value!.width;
  const H = canvas.value!.height;
  const margin = 60;
  const fitScale = Math.min((W - margin * 2) / worldW, (H - margin * 2) / worldH);
  const drawScale = fitScale * scale;
  const drawOffsetX = margin - minX * drawScale + (W - margin * 2 - worldW * drawScale) / 2;
  const drawOffsetY = margin - minY * drawScale + (H - margin * 2 - worldH * drawScale) / 2;

  function toScreen(x: number, y: number): [number, number] {
    return [x * drawScale + drawOffsetX, y * drawScale + drawOffsetY];
  }

  // First try to find a node (higher priority)
  let bestNodeDist = Infinity;
  let bestNodeId: number | null = null;
  for (const node of nodes) {
    const [nx, ny] = toScreen(node.x, node.y);
    const dist = Math.sqrt((mx - nx) ** 2 + (my - ny) ** 2);
    const hitRadius = (node.fixedX || node.fixedY) ? 30 : 14;
    if (dist < hitRadius && dist < bestNodeDist) {
      bestNodeDist = dist;
      bestNodeId = node.id;
    }
  }

  if (bestNodeId !== null) {
    store.selectNode(bestNodeId);
    store.selectElement(null);
    draw();
    return;
  }

  // Find nearest element
  let bestDist = 15;
  let bestId: number | null = null;

  for (const el of elements) {
    const n1 = nodes.find((n) => n.id === el.nodeIds[0]);
    const n2 = nodes.find((n) => n.id === el.nodeIds[1]);
    if (!n1 || !n2) continue;

    const x1 = n1.x * drawScale + drawOffsetX;
    const y1 = n1.y * drawScale + drawOffsetY;
    const x2 = n2.x * drawScale + drawOffsetX;
    const y2 = n2.y * drawScale + drawOffsetY;

    // Point-to-segment distance
    const dx = x2 - x1;
    const dy = y2 - y1;
    const len2 = dx * dx + dy * dy;
    if (len2 === 0) continue;
    let t = ((mx - x1) * dx + (my - y1) * dy) / len2;
    t = Math.max(0, Math.min(1, t));
    const px = x1 + t * dx;
    const py = y1 + t * dy;
    const dist = Math.sqrt((mx - px) ** 2 + (my - py) ** 2);

    if (dist < bestDist) {
      bestDist = dist;
      bestId = el.id;
    }
  }

  store.selectElement(bestId);
  store.selectNode(null);
  draw();
}

onMounted(() => {
  nextTick(draw);
});

watch(
  () => [
    store.model,
    store.result,
    store.showDeformed,
    store.deformationScale,
    store.selectedElement,
    store.selectedNode,
    store.heatmapMode,
    store.elementColors,
  ],
  () => nextTick(draw),
  { deep: true }
);
</script>

<template>
  <canvas
    ref="canvas"
    width="800"
    height="500"
    class="w-full rounded-lg border border-slate-700 cursor-crosshair"
    @mousedown="handleMouseDown"
    @mousemove="handleMouseMove"
    @mouseup="handleMouseUp"
    @mouseleave="handleMouseUp"
    @wheel="handleWheel"
    @click="handleClick"
  />
</template>
