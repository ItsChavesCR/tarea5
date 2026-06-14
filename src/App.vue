<template>
  <div class="app">
    <header class="topbar">
      <div class="brand">
        <i class="pi pi-book"></i>
        <span>Sistema de Biblioteca</span>
      </div>
      <i class="pi pi-user user-icon"></i>
    </header>

    <div class="layout">
      <aside class="sidebar">
        <Accordion :value="['autores', 'libros']" multiple>
          <AccordionPanel value="autores">
            <AccordionHeader>
              <i class="pi pi-user"></i> Autores
            </AccordionHeader>
            <AccordionContent>
              <div class="side-actions">
                <Button label="Nuevo" icon="pi pi-plus" severity="success" outlined />
                <Button label="Borrar" icon="pi pi-trash" severity="danger" outlined />
              </div>
              <Listbox v-model="autorSeleccionado" :options="autores" optionLabel="nombre" />
            </AccordionContent>
          </AccordionPanel>

          <AccordionPanel value="libros">
            <AccordionHeader>
              <i class="pi pi-book"></i> Libros
            </AccordionHeader>
            <AccordionContent>
              <div class="side-actions">
                <Button label="Nuevo" icon="pi pi-plus" severity="success" outlined />
                <Button label="Borrar" icon="pi pi-trash" severity="danger" outlined />
              </div>
              <Listbox v-model="libroSeleccionado" :options="libros" optionLabel="nombre" />
            </AccordionContent>
          </AccordionPanel>

          <AccordionPanel value="editoriales">
            <AccordionHeader>
              <i class="pi pi-building"></i> Editoriales
            </AccordionHeader>
            <AccordionContent>
              <Listbox v-model="editorialSeleccionada" :options="editoriales" optionLabel="nombre" />
            </AccordionContent>
          </AccordionPanel>

          <AccordionPanel value="clasificacion">
            <AccordionHeader>
              <i class="pi pi-tags"></i> Clasificación
            </AccordionHeader>
            <AccordionContent>
              <Listbox :options="clasificaciones" />
            </AccordionContent>
          </AccordionPanel>
        </Accordion>
      </aside>

      <main class="content">
        <Tabs value="libro">
          <TabList>
            <Tab value="autor"><i class="pi pi-user"></i> Autor</Tab>
            <Tab value="libro"><i class="pi pi-book"></i> Libro</Tab>
            <Tab value="editorial"><i class="pi pi-building"></i> Editorial</Tab>
          </TabList>

          <TabPanels>
            <TabPanel value="autor">
              <section class="card">
                <h2><i class="pi pi-user"></i> Detalle de autor</h2>

                <div class="formgrid grid">
                  <div class="field col-12 md:col-6">
                    <label>Nombre</label>
                    <InputText v-model="autorSeleccionado.nombre" class="w-full" />
                  </div>

                  <div class="field col-12 md:col-6">
                    <label>Ocupación</label>
                    <InputText v-model="autorSeleccionado.ocupacion" class="w-full" />
                  </div>

                  <div class="field col-12 md:col-6">
                    <label>Nacionalidad</label>
                    <Select v-model="autorSeleccionado.nacionalidad" :options="nacionalidades" class="w-full" />
                  </div>

                  <div class="field col-12 md:col-6">
                    <label>Género</label>
                    <MultiSelect v-model="autorSeleccionado.generos" :options="generos" class="w-full" />
                  </div>

                  <div class="field col-12 md:col-6">
                    <label>Seudónimo</label>
                    <InputText v-model="autorSeleccionado.seudonimo" class="w-full" />
                  </div>
                </div>

                <DataTable :value="librosAutor" class="mt-4">
                  <Column field="nombre" header="Libro" />
                  <Column field="editorial" header="Editorial" />
                  <Column field="anio" header="Año" />
                  <Column field="edicion" header="Edición" />
                </DataTable>

                <div class="footer-buttons">
                  <Button label="Cancelar" icon="pi pi-times" severity="secondary" outlined />
                  <Button label="OK" icon="pi pi-check" />
                </div>
              </section>
            </TabPanel>

            <TabPanel value="libro">
              <section class="card">
                <h2><i class="pi pi-book"></i> Detalle de libro</h2>

                <div class="book-layout">
                  <div>
                    <div class="formgrid grid">
                      <div class="field col-12">
                        <label>Nombre</label>
                        <InputText v-model="libroSeleccionado.nombre" class="w-full" />
                      </div>

                      <div class="field col-12">
                        <label>ISBN</label>
                        <InputText v-model="libroSeleccionado.isbn" class="w-full" />
                      </div>

                      <div class="field col-12 md:col-6">
                        <label>Año</label>
                        <InputNumber v-model="libroSeleccionado.anio" class="w-full" />
                      </div>

                      <div class="field col-12 md:col-6">
                        <label>Edición</label>
                        <Select v-model="libroSeleccionado.edicion" :options="ediciones" class="w-full" />
                      </div>

                      <div class="field col-12 md:col-8">
                        <label>Editorial</label>
                        <Select
                          v-model="libroSeleccionado.editorial"
                          :options="editoriales"
                          optionLabel="nombre"
                          optionValue="nombre"
                          class="w-full"
                        />
                      </div>

                      <div class="field col-12 md:col-4 button-column">
                        <Button label="Cambiar editorial" icon="pi pi-pencil" outlined />
                      </div>

                      <div class="field col-12 md:col-8">
                        <label>Autores</label>
                        <Listbox v-model="autorSeleccionado" :options="autores" optionLabel="nombre" />
                      </div>

                      <div class="field col-12 md:col-4 button-column">
                        <Button label="Agregar autor" icon="pi pi-plus" severity="success" outlined />
                        <Button label="Eliminar autor" icon="pi pi-trash" severity="danger" outlined />
                      </div>
                    </div>
                  </div>

                  <div class="cover-card">
                    <img src="https://covers.openlibrary.org/b/title/Adventures%20of%20Tom%20Sawyer-L.jpg" />
                  </div>
                </div>

                <div class="footer-buttons">
                  <Button label="Cancelar" icon="pi pi-times" severity="secondary" outlined />
                  <Button label="OK" icon="pi pi-check" />
                </div>
              </section>

              <div class="bottom-grid">
                <section class="card">
                  <h2><i class="pi pi-info-circle"></i> Información adicional</h2>
                  <DataTable :value="capitulos">
                    <Column field="capitulo" header="Capítulo" />
                    <Column field="descripcion" header="Descripción" />
                    <Column field="paginas" header="Páginas" />
                  </DataTable>
                </section>

                <section class="summary">
                  <h2><i class="pi pi-list"></i> Resumen</h2>
                  <p>
                    Tom Sawyer es un niño travieso y curioso que vive junto al río Mississippi.
                    A través de aventuras emocionantes aprende importantes lecciones sobre la
                    amistad, el valor y la honestidad.
                  </p>
                  <Button label="Ver más información" icon="pi pi-info-circle" outlined />
                </section>
              </div>
            </TabPanel>

            <TabPanel value="editorial">
              <section class="card">
                <h2><i class="pi pi-building"></i> Detalle de editorial</h2>

                <div class="formgrid grid">
                  <div class="field col-12 md:col-6">
                    <label>Nombre</label>
                    <InputText v-model="editorialSeleccionada.nombre" class="w-full" />
                  </div>

                  <div class="field col-12 md:col-6">
                    <label>País</label>
                    <InputText v-model="editorialSeleccionada.pais" class="w-full" />
                  </div>

                  <div class="field col-12 md:col-6">
                    <label>Ciudad</label>
                    <InputText v-model="editorialSeleccionada.ciudad" class="w-full" />
                  </div>

                  <div class="field col-12 md:col-6">
                    <label>Año de fundación</label>
                    <InputNumber v-model="editorialSeleccionada.fundacion" class="w-full" />
                  </div>
                </div>

                <DataTable :value="librosEditorial" class="mt-4">
                  <Column field="nombre" header="Libro" />
                  <Column field="autor" header="Autor" />
                  <Column field="anio" header="Año" />
                  <Column field="edicion" header="Edición" />
                </DataTable>

                <div class="footer-buttons">
                  <Button label="Cancelar" icon="pi pi-times" severity="secondary" outlined />
                  <Button label="OK" icon="pi pi-check" />
                </div>
              </section>
            </TabPanel>
          </TabPanels>
        </Tabs>
      </main>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    const autores = [
      { id: 1, nombre: 'Allan Poe', ocupacion: 'Escritor', nacionalidad: 'USA', seudonimo: 'Edgar Allan Poe', generos: ['Terror'] },
      { id: 2, nombre: 'Mark Twain', ocupacion: 'Escritor', nacionalidad: 'USA', seudonimo: 'Mark Twain', generos: ['Humor', 'Sátira', 'Aventuras'] },
      { id: 3, nombre: 'Lewis Carroll', ocupacion: 'Escritor', nacionalidad: 'Reino Unido', seudonimo: 'Lewis Carroll', generos: ['Fantasía'] }
    ]

    const libros = [
      { id: 1, nombre: 'Las aventuras de Tom Sawyer', isbn: '12244-5678-45', anio: 2004, edicion: '5ta', editorial: 'Ediciones Alfaguara', autor: 'Mark Twain' },
      { id: 2, nombre: 'El Conde Drácula', isbn: '33221-4567-87', anio: 1897, edicion: '2da', editorial: 'Penguin Books', autor: 'Bram Stoker' },
      { id: 3, nombre: 'Alicia en el país de las maravillas', isbn: '88321-9912-00', anio: 1865, edicion: '1ra', editorial: 'Macmillan', autor: 'Lewis Carroll' },
      { id: 4, nombre: 'El príncipe y el mendigo', isbn: '77112-3321-98', anio: 1995, edicion: '5ta', editorial: 'Alfaguara', autor: 'Mark Twain' }
    ]

    const editoriales = [
      { id: 1, nombre: 'Ediciones Alfaguara', pais: 'España', ciudad: 'Madrid', fundacion: 1964 },
      { id: 2, nombre: 'Penguin Books', pais: 'Reino Unido', ciudad: 'Londres', fundacion: 1935 },
      { id: 3, nombre: 'Macmillan', pais: 'Reino Unido', ciudad: 'Londres', fundacion: 1843 }
    ]

    return {
      autores,
      libros,
      editoriales,
      autorSeleccionado: autores[1],
      libroSeleccionado: libros[0],
      editorialSeleccionada: editoriales[0],
      nacionalidades: ['USA', 'España', 'Reino Unido', 'Francia'],
      generos: ['Humor', 'Sátira', 'Aventuras', 'Terror', 'Fantasía'],
      ediciones: ['1ra', '2da', '3ra', '4ta', '5ta'],
      clasificaciones: ['Literatura clásica', 'Novela', 'Aventura', 'Terror', 'Fantasía'],
      capitulos: [
        { capitulo: 1, descripcion: 'Tom Sawyer conocido por primera vez', paginas: 15 },
        { capitulo: 2, descripcion: 'La cerca de los tres muchachos', paginas: 18 },
        { capitulo: 3, descripcion: 'Tom y el doctor Robinson', paginas: 20 },
        { capitulo: 4, descripcion: 'El cementerio de medianoche', paginas: 22 },
        { capitulo: 5, descripcion: 'El tesoro escondido', paginas: 25 }
      ]
    }
  },

  computed: {
    librosAutor() {
      return this.libros.filter(libro => libro.autor === this.autorSeleccionado.nombre)
    },
    librosEditorial() {
      return this.libros.filter(libro => libro.editorial === this.editorialSeleccionada.nombre || libro.editorial === 'Alfaguara')
    }
  }
}
</script>

<style>
body {
  margin: 0;
  background: #f4f7fb;
  font-family: Inter, Arial, sans-serif;
  color: #0f172a;
}

.app {
  min-height: 100vh;
}

.topbar {
  height: 68px;
  background: linear-gradient(135deg, #0f172a, #1e3a8a);
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 30px;
  box-shadow: 0 4px 18px rgba(15, 23, 42, .3);
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
  font-size: 24px;
  font-weight: 700;
}

.brand i {
  background: #2563eb;
  padding: 12px;
  border-radius: 12px;
}

.user-icon {
  font-size: 22px;
}

.layout {
  display: grid;
  grid-template-columns: 330px 1fr;
  gap: 28px;
  padding: 24px;
}

.sidebar {
  background: linear-gradient(180deg, #1e3a8a, #334155);
  padding: 20px;
  border-radius: 18px;
  height: fit-content;
}

.content {
  min-width: 0;
}

.card {
  background: white;
  border-radius: 18px;
  padding: 24px;
  box-shadow: 0 8px 28px rgba(15, 23, 42, .08);
  border: 1px solid #e5e7eb;
}

.card h2,
.summary h2 {
  color: #2563eb;
  font-size: 22px;
  margin-top: 0;
  border-bottom: 2px solid #e5e7eb;
  padding-bottom: 14px;
}

.book-layout {
  display: grid;
  grid-template-columns: 1fr 260px;
  gap: 34px;
}

.cover-card {
  display: flex;
  justify-content: center;
  align-items: start;
}

.cover-card img {
  width: 230px;
  height: 340px;
  object-fit: cover;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(15, 23, 42, .18);
}

.side-actions {
  display: flex;
  gap: 10px;
  margin-bottom: 14px;
}

.button-column {
  display: flex;
  flex-direction: column;
  gap: 12px;
  justify-content: end;
}

.footer-buttons {
  border-top: 1px solid #d1d5db;
  margin-top: 24px;
  padding-top: 16px;
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}

.bottom-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
  margin-top: 22px;
}

.summary {
  background: #fffbeb;
  border: 1px solid #fde68a;
  border-radius: 18px;
  padding: 24px;
  box-shadow: 0 8px 28px rgba(15, 23, 42, .06);
}

.summary h2 {
  color: #f59e0b;
}

.summary p {
  line-height: 1.7;
}

.p-accordionpanel {
  margin-bottom: 12px;
  border-radius: 12px;
  overflow: hidden;
  border: none;
}

.p-accordionheader {
  background: #0f172a !important;
  color: white !important;
  font-weight: 700;
}

.p-accordioncontent-content {
  padding: 14px !important;
}

.p-listbox {
  border: none !important;
}

.p-listbox-option.p-listbox-option-selected {
  background: #dbeafe !important;
  color: #1d4ed8 !important;
}

.p-tablist-tab-list {
  gap: 10px;
}

.p-tab {
  border-radius: 12px 12px 0 0 !important;
  padding: 14px 28px !important;
}

.p-tab-active {
  color: #2563eb !important;
}

.p-inputtext,
.p-inputnumber,
.p-select,
.p-multiselect {
  border-radius: 10px !important;
}

@media(max-width: 950px) {
  .layout,
  .book-layout,
  .bottom-grid {
    grid-template-columns: 1fr;
  }
}
</style>