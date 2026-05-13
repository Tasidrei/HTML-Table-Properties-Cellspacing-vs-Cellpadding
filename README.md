<!DOCTYPE html>
<html>
<head>
  <style>
    /* Common border style for both tables */
    table, th, td {
      border: 1px solid black;
    }

    /* Table 1: Cellspacing example */
    .cellspacing-table {
      border-spacing: 30px; /* space between cells */
      margin-bottom: 40px;
      width: 100%;
      text-align: center;
      background-color: #f9f9f9;
    }

    /* Table 2: Cellpadding example */
    .cellpadding-table {
      border-collapse: collapse; /* removes spacing between borders */
      width: 100%;
      background-color: #f8f5f5;
      
    }

    .cellpadding-table th, .cellpadding-table td {
      padding: 15px; /* space inside cells */
    }

    h2 {
      margin-top: 40px;
    }
  </style>
</head>
<body>

  <!-- Cellspacing Example -->
  <h2>Cellspacing</h2>
  <p>Change the space between the cells with the <code>border-spacing</code> property.</p>

  <table class="cellspacing-table">
    <tr>
      <th>Firstname</th>
      <th>Lastname</th>
      <th>Age</th>
    </tr>
    <tr>
      <td>Jill</td>
      <td>Smith</td>
      <td>50</td>
    </tr>
    <tr>
      <td>Eve</td>
      <td>Jackson</td>
      <td>60</td>
    </tr>
    <tr>
      <td>John</td>
      <td>Doe</td>
      <td>70</td>
    </tr>
  </table>

  <!-- Cellpadding Example -->
  <h2>Cellpadding</h2>
  <p>Cell padding specifies the space between the cell content and its borders.</p>

  <table class="cellpadding-table">
    <tr>
      <th>Firstname</th>
      <th>Lastname</th>
      <th>Age</th>
    </tr>
    <tr>
      <td>Peter</td>
      <td>Roath</td>
      <td>40</td>
    </tr>
    <tr>
      <td>James</td>
      <td>Smirth</td>
      <td>30</td>
    </tr>
    <tr>
      <td>Victor</td>
      <td>Clapp</td>
      <td>20</td>
    </tr>
  </table>

  <p><strong>Tip:</strong> Try changing <code>border-spacing</code> or <code>padding</code> values to see the difference.</p>

</body>
</html>

