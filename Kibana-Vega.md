```hjson
{
  $schema: https://vega.github.io/schema/vega-lite/v2.json
  
  data: {
    url: {
      index: kibana_sample_data_ecommerce
      %context%: true
      %timefield%: order_date
      body: {
        size: 1
      }
    }
    format: {
      property: hits.hits
    }
  }
  width: 300
  height: 150
  autosize: fit
  title: {
    text: Order Details
    fontSize: 24
    fontWeight: normal
    anchor: start
  }
  layer: [
    {
      mark: {
        type: text
        fontSize: 24
        dx: -300
        dy: -130
      }
      encoding: {
        text: {
          value: Order Id:
        }
        color: {
          value: black
        }
      }
    }
    {
      mark: {
        type: text
        fontSize: 14
        dx: -200
        dy: -130
      }
      encoding: {
        text: {
          field: _source.order_id
        }
        color: {
          value: black
        }
      }
    }
    {
      mark: {
        type: text
        fontSize: 24
        dx: -290
        dy: -100
      }
      encoding: {
        text: {
          value: Full Name:
        }
        color: {
          value: black
        }
      }
    }
    {
      mark: {
        type: text
        fontSize: 14
        dx: -170
        dy: -100
      }
      encoding: {
        text: {
          field: _source.customer_full_name
        }
        color: {
          value: black
        }
      }
    }
    {
      mark: {
        type: text
        fontSize: 24
        dx: -270
        dy: -70
      }
      encoding: {
        text: {
          value: Taxable Price:
        }
        color: {
          value: black
        }
      }
    }
    {
      mark: {
        type: text
        fontSize: 14
        dx: -170
        dy: -70
      }
      encoding: {
        text: {
          field: _source.taxful_total_price
        }
        color: {
          value: black
        }
      }
    }
  ]
}
```