# canopy/chart

Declarative SVG charting for Canopy applications. Compose line, bar, area, scatter, and pie charts from typed layer values. Charts render as inline SVG, scale perfectly at any display density, and carry ARIA markup for screen reader accessibility.

## Features

- **Composable layers**: Build charts by combining `Layer` values — axes, data series, and legends stack in order
- **Multiple chart types**: Line, bar, area, scatter, and pie charts
- **Responsive layout**: `responsiveChart` observes container width via ResizeObserver
- **Theming**: Light and dark themes; bring your own via `Chart.Theme`
- **Tooltips**: Hover and focus tooltips via `Chart.Tooltip`
- **Accessibility**: ARIA labels on data points; associate with the chart via `chartId`
- **Easy API**: `Chart.Easy` for common charts with minimal configuration

## Installation

```
canopy install canopy/chart
```

## Quick Start

```canopy
import Chart
import Chart.Line as Line
import Chart.Axis as Axis
import Chart.Theme as Theme


type alias Model =
    { data : List Point
    }


view : Model -> Html msg
view model =
    Chart.chart
        { width = 600
        , height = 300
        , padding = { top = 20, right = 20, bottom = 40, left = 50 }
        , theme = Theme.light
        , responsive = False
        , chartId = "revenue-chart"
        }
        [ Axis.xAxis Axis.defaultX
        , Axis.yAxis Axis.defaultY
        , Line.layer
            { stroke = "#4f87ff"
            , strokeWidth = 2
            , curve = Line.monotone
            , dot = Line.dot 4
            }
            model.data
        ]
```

For quick charts with sensible defaults, use `Chart.Easy`:

```canopy
import Chart.Easy as Easy

Easy.lineChart 600 300 model.data
Easy.barChart 600 300 model.labelledData
Easy.pieChart 300 model.slices
```

## Modules

### Chart

Root module. All charts are built by passing a `ChartConfig` and a list of `Layer` values to one of the three entry points.

```canopy
-- Fixed size
Chart.chart : ChartConfig -> List Layer -> Html msg

-- Fixed size, convenience wrapper (no padding or theme config)
Chart.simpleChart : Int -> Int -> List Layer -> Html msg

-- Observes container width; height is computed from aspect ratio
Chart.responsiveChart : List Layer -> Html msg
```

`responsiveChart` requires the parent element to have an explicit width. An unconstrained parent (for example, a flex item that sizes to content) will result in a chart of zero width.

### Chart.Easy

One-function wrappers for the most common chart configurations. No layer composition required.

```canopy
Chart.Easy.lineChart : Int -> Int -> List Point -> Html msg
Chart.Easy.barChart  : Int -> Int -> List ( String, Float ) -> Html msg
Chart.Easy.areaChart : Int -> Int -> List Point -> Html msg
Chart.Easy.pieChart  : Int -> List Slice -> Html msg
```

### Chart.Line

Line series layer.

```canopy
Chart.Line.layer : LineConfig -> List Point -> Layer

type alias LineConfig =
    { stroke : String
    , strokeWidth : Float
    , curve : Curve
    , dot : DotConfig
    }

-- Curve interpolations
Chart.Line.linear    : Curve
Chart.Line.monotone  : Curve   -- smooth, does not overshoot data
Chart.Line.step      : Curve
Chart.Line.stepBefore : Curve
Chart.Line.stepAfter  : Curve

-- Dot markers
Chart.Line.noDot   : DotConfig
Chart.Line.dot     : Float -> DotConfig   -- radius
Chart.Line.dotWith : DotSpec -> DotConfig
```

### Chart.Bar

Bar series layer. Supports grouped and stacked layouts.

```canopy
Chart.Bar.layer : BarConfig -> List ( String, Float ) -> Layer

type alias BarConfig =
    { fill : String
    , barWidth : BarWidth
    , layout : BarLayout
    }

type BarWidth
    = BandWidth           -- fill band minus padding (default)
    | FixedWidth Float    -- fixed px width

type BarLayout
    = Grouped
    | Stacked
```

### Chart.Area

Area series layer. Fills the region between the line and a baseline (default zero).

```canopy
Chart.Area.layer : AreaConfig -> List Point -> Layer

type alias AreaConfig =
    { fill : String
    , fillOpacity : Float
    , stroke : String
    , strokeWidth : Float
    , curve : Curve
    , baseline : Float
    }
```

### Chart.Scatter

Scatter plot layer.

```canopy
Chart.Scatter.layer : ScatterConfig -> List Point -> Layer

type alias ScatterConfig =
    { fill : String
    , radius : Float
    , shape : Shape
    }

type Shape
    = Circle
    | Square
    | Triangle
    | Diamond
    | Cross
```

### Chart.Pie

Pie and donut chart layer. Pie charts do not use the Cartesian coordinate system — pass `Chart.Pie.layer` as the sole layer to `Chart.chart` or use `Chart.Easy.pieChart`.

```canopy
Chart.Pie.layer : PieConfig -> List Slice -> Layer

type alias PieConfig =
    { innerRadius : Float   -- 0 = pie, 0.5 = donut with 50% hole
    , padAngle : Float
    , cornerRadius : Float
    }

type alias Slice =
    { value : Float
    , label : String
    , fill : String
    }
```

### Chart.Axis

Axis layers for Cartesian charts. Axes are `Layer` values placed before data series layers so they render behind the data.

```canopy
Chart.Axis.xAxis : AxisConfig -> Layer
Chart.Axis.yAxis : AxisConfig -> Layer

-- Defaults
Chart.Axis.defaultX : AxisConfig
Chart.Axis.defaultY : AxisConfig

type alias AxisConfig =
    { ticks : TickCount
    , tickFormat : Float -> String
    , gridLines : Bool
    , label : String
    }

type TickCount
    = Auto
    | Count Int
    | Values (List Float)
```

### Chart.Scale

Access or override the scale computed from data. Useful for setting explicit domains or synchronising multiple charts.

```canopy
Chart.Scale.xDomain : ( Float, Float ) -> Layer
Chart.Scale.yDomain : ( Float, Float ) -> Layer
Chart.Scale.xBand   : List String -> Layer
```

### Chart.Theme

Visual theme for all chart elements. Pass a `Theme` in `ChartConfig`.

```canopy
Chart.Theme.light  : Theme
Chart.Theme.dark   : Theme

Chart.Theme.custom
    { background = "transparent"
    , gridLine = "#e5e7eb"
    , tickLabel = "#6b7280"
    , axisLine = "#d1d5db"
    }
```

### Chart.Legend

Legend layer. Draws a colour key for all data series in the chart.

```canopy
Chart.Legend.legend : LegendConfig -> Layer

type alias LegendConfig =
    { position : LegendPosition
    , orientation : Orientation
    }

type LegendPosition
    = TopRight | TopLeft | BottomRight | BottomLeft | Custom Float Float
```

### Chart.Tooltip

Hover and keyboard-focus tooltips. The tooltip layer intercepts pointer events and renders a floating panel with data point values.

```canopy
Chart.Tooltip.tooltip : TooltipConfig -> Layer

type alias TooltipConfig =
    { render : List TooltipPoint -> Html msg
    , trigger : TooltipTrigger
    }

type TooltipTrigger
    = HoverNearest
    | HoverExact
    | FocusOnly
```

### Chart.Accessibility

Accessibility layer that generates `<title>`, `<desc>`, and per-series `<g aria-label>` markup. Always include this layer and set `chartId` in `ChartConfig`.

```canopy
Chart.Accessibility.accessibility : AccessibilityConfig -> Layer

type alias AccessibilityConfig =
    { title : String
    , description : String
    , seriesLabels : List String
    }
```

When `chartId` is set, `Chart.Accessibility` associates the chart title with the SVG via `aria-labelledby`, and the description via `aria-describedby`. Without `chartId`, these associations cannot be made and the chart will be opaque to screen readers.

### Chart.Interaction

Pan and zoom interactions for exploratory data charts.

```canopy
Chart.Interaction.pannable : Layer
Chart.Interaction.zoomable : ZoomConfig -> Layer

type alias ZoomConfig =
    { min : Float
    , max : Float
    , step : Float
    }
```

## Types

```canopy
type alias ChartConfig =
    { width : Int
    , height : Int
    , padding : Padding
    , theme : Theme
    , responsive : Bool
    , chartId : String
    }

type alias Padding =
    { top : Float
    , right : Float
    , bottom : Float
    , left : Float
    }

type Dimension
    = Px Float
    | Percent Float

type alias Point =
    { x : Float
    , y : Float
    }

type Layer = ...
type Theme = ...
```

## Architecture

All charts are SVG. Each `Layer` value is a description of one visual component — an axis, a data series, a legend, or an annotation. When passed to `Chart.chart`, layers are composed in order over a shared coordinate system derived from the data extent across all series layers.

Scale computation is automatic: the x and y domains are inferred from the union of all data passed to series layers. Override with `Chart.Scale.xDomain` or `Chart.Scale.yDomain` layers placed before the data layers.

`responsiveChart` uses a `ResizeObserver` on the chart's container element. The observed width is stored in the chart's internal state via a port, and the chart re-renders at the new size. Because this involves a port round-trip, there may be a single frame where the chart renders at its initial estimated width before the observer fires.

## License

BSD-3-Clause
