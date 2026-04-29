# Spanish ID Validators (DNI, NIE, CIF, RFC, RUT, RUC, NIT, CUIT, IBAN)

Reference implementation of identity document validation algorithms used at [haz.tools/c/validar](https://haz.tools/c/validar).

## Algorithms

| Document | Country | Algorithm |
|----------|---------|-----------|
| DNI | Spain | Módulo 23 |
| NIE | Spain | Módulo 23 (with X→0, Y→1, Z→2 substitution) |
| CIF | Spain | Weighted sum with control digit |
| IBAN | SEPA | Módulo 97 (ISO 13616) |
| RFC | Mexico | Sequence + 2-character control |
| RUT | Chile | Módulo 11 with digit verifier |
| RUC | Peru | 11 digits, taxpayer category prefix |
| NIT | Colombia | Variable + digit verifier (DIAN) |
| CUIT | Argentina | 11 digits with gender prefix + Luhn-like control |

## DNI (Spain)

```javascript
function validarDNI(dni) {
  const LETRAS = 'TRWAGMYFPDXBNJZSQVHLCKE';
  const match = dni.toUpperCase().match(/^([0-9]{8})([A-Z])$/);
  if (!match) return false;
  const numero = parseInt(match[1], 10);
  return match[2] === LETRAS[numero % 23];
}
```

## NIE (Spain)

```javascript
function validarNIE(nie) {
  const LETRAS = 'TRWAGMYFPDXBNJZSQVHLCKE';
  const match = nie.toUpperCase().match(/^([XYZ])([0-9]{7})([A-Z])$/);
  if (!match) return false;
  const prefijo = { X: '0', Y: '1', Z: '2' }[match[1]];
  const numero = parseInt(prefijo + match[2], 10);
  return match[3] === LETRAS[numero % 23];
}
```

## IBAN (SEPA)

```javascript
function validarIBAN(iban) {
  iban = iban.replace(/\s/g, '').toUpperCase();
  if (!/^[A-Z]{2}[0-9]{2}[A-Z0-9]+$/.test(iban)) return false;

  const reordenado = iban.slice(4) + iban.slice(0, 4);
  const numerico = reordenado.replace(/[A-Z]/g, c =>
    (c.charCodeAt(0) - 55).toString()
  );

  let resto = 0;
  for (const digito of numerico) {
    resto = (resto * 10 + parseInt(digito, 10)) % 97;
  }

  return resto === 1;
}
```

The block-modulo approach is necessary because the substituted IBAN exceeds `Number.MAX_SAFE_INTEGER` (2⁵³ - 1).

## Live demos

- [DNI/NIE/CIF validator](https://haz.tools/h/validador-documento-identidad)
- [IBAN validator](https://haz.tools/h/validador-iban)
- [Other iberoamerican docs](https://haz.tools/c/validar)

## Why these algorithms matter

Validating an ID before submitting it to an API or printing it on an invoice prevents the most common error type: typos. The mathematical structure of these documents detects ~99% of single-digit errors and ~95% of adjacent-digit transpositions.

## License

MIT.

## Source

Full implementation at [haz.tools](https://haz.tools/?utm_source=github&utm_medium=web2&utm_campaign=backlinks2026).
