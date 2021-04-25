Welcome to the crypto_dash wiki!

Place for me to keep good react notes



Map function example:
`  let evs = [];`
  `if (data !== undefined && data.length !== 0) {`
      `data.map((item, index) =>`
        `evs[index] = {title:item.title, date:new Date(item.date)}`
      `)`
    `}`