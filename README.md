# React CRUD operation with this REST API

This project now exposes real in-memory CRUD endpoints for `Employee` data:

- `GET /employees`
- `GET /employees/{id}`
- `POST /employees`
- `PUT /employees/{id}`
- `DELETE /employees/{id}`

## React example

Use this `App.jsx` in a React app (`http://localhost:3000`) to perform CRUD operations.

```jsx
import { useEffect, useState } from "react";

const emptyForm = { name: "", age: "", location: "", email: "", department: "" };

export default function App() {
  const [employees, setEmployees] = useState([]);
  const [form, setForm] = useState(emptyForm);
  const [editingId, setEditingId] = useState(null);

  const loadEmployees = async () => {
    const response = await fetch("http://localhost:8080/employees");
    const data = await response.json();
    setEmployees(data);
  };

  useEffect(() => {
    loadEmployees();
  }, []);

  const onChange = (e) => setForm({ ...form, [e.target.name]: e.target.value });

  const onSubmit = async (e) => {
    e.preventDefault();
    const method = editingId ? "PUT" : "POST";
    const url = editingId
      ? `http://localhost:8080/employees/${editingId}`
      : "http://localhost:8080/employees";

    await fetch(url, {
      method,
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ ...form, age: Number(form.age) }),
    });

    setForm(emptyForm);
    setEditingId(null);
    loadEmployees();
  };

  const onEdit = (employee) => {
    setEditingId(employee.id);
    setForm({ ...employee, age: String(employee.age) });
  };

  const onDelete = async (id) => {
    await fetch(`http://localhost:8080/employees/${id}`, { method: "DELETE" });
    loadEmployees();
  };

  return (
    <main style={{ maxWidth: 900, margin: "2rem auto", fontFamily: "Arial" }}>
      <h1>Employee CRUD</h1>

      <form onSubmit={onSubmit} style={{ display: "grid", gap: 8 }}>
        {Object.keys(emptyForm).map((field) => (
          <input
            key={field}
            name={field}
            placeholder={field}
            value={form[field]}
            onChange={onChange}
            required
          />
        ))}
        <button type="submit">{editingId ? "Update" : "Create"} Employee</button>
      </form>

      <hr />

      <table width="100%" cellPadding="8">
        <thead>
          <tr>
            <th>ID</th><th>Name</th><th>Age</th><th>Location</th><th>Email</th><th>Department</th><th>Actions</th>
          </tr>
        </thead>
        <tbody>
          {employees.map((employee) => (
            <tr key={employee.id}>
              <td>{employee.id}</td>
              <td>{employee.name}</td>
              <td>{employee.age}</td>
              <td>{employee.location}</td>
              <td>{employee.email}</td>
              <td>{employee.department}</td>
              <td>
                <button onClick={() => onEdit(employee)}>Edit</button>{" "}
                <button onClick={() => onDelete(employee.id)}>Delete</button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </main>
  );
}
```

## Run backend

```bash
./mvnw spring-boot:run
```
