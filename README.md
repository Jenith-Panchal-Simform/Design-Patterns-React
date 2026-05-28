## Design Patterns in React

### 1.Compound Components
- Compound Components were introduced to solve problems like prop explosion, tight coupling, poor flexibility, and low maintainability in large reusable UI components (like Modal, Tabs, Accordion). Instead of controlling everything through many props, React allows related subcomponents to share implicit state using Context and composition. This creates a more predictable, composable, and declarative API such as:

<Modal>
  <Modal.Header />
  <Modal.Body />
</Modal>