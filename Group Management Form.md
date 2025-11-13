'use client';
import { ActionResponse } from '@/lib/utils';
import React, { useTransition, useRef, useState, useEffect } from 'react';

// Tipografi untuk Model Data (Disajikan sebagai Type Mock)
type CellGroup = { id: string, name: string, leaderId: string | null };
type UserOption = { id: string, fullName: string };

interface GroupFormProps {
  group?: CellGroup; // Jika ada, ini mode edit
  leaderOptions: UserOption[]; // Daftar User yang bisa jadi leader
  action: (formData: FormData) => Promise<ActionResponse>;
}

export default function GroupForm({ group, leaderOptions, action }: GroupFormProps) {
  const [isPending, startTransition] = useTransition();
  const formRef = useRef<HTMLFormElement>(null);
  const [message, setMessage] = useState<ActionResponse>({});
  
  // State untuk leader yang dipilih (optional untuk user experience)
  const [selectedLeader, setSelectedLeader] = useState(group?.leaderId || '');
  
  useEffect(() => {
    if (message.success || message.error) {
      const timer = setTimeout(() => setMessage({}), 5000);
      return () => clearTimeout(timer);
    }
  }, [message]);


  const handleSubmit = (formData: FormData) => {
    setMessage({});
    startTransition(async () => {
      const result = await action(formData);
      setMessage(result);
      if (result.success && !group) {
        // Clear form setelah sukses buat baru
        formRef.current?.reset();
        setSelectedLeader('');
      }
    });
  };

  return (
    <form ref={formRef} action={handleSubmit} className="space-y-6 bg-white p-6 rounded-xl shadow-lg">
      <h2 className="text-2xl font-semibold text-gray-800">
        {group ? 'Edit Kelompok Sel' : 'Tambah Kelompok Sel Baru'}
      </h2>
      
      {message.success && (
        <p className="p-3 bg-green-100 text-green-700 rounded-lg">{message.success}</p>
      )}
      {message.error && (
        <p className="p-3 bg-red-100 text-red-700 rounded-lg">{message.error}</p>
      )}
      
      {/* Hidden ID for Update */}
      {group && <input type="hidden" name="id" value={group.id} />}
      
      {/* Nama Komsel */}
      <div>
        <label htmlFor="name" className="block text-sm font-medium text-gray-700 mb-1">
          Nama Kelompok Sel
        </label>
        <input
          id="name"
          name="name"
          type="text"
          required
          defaultValue={group?.name || ''}
          className="w-full p-3 border border-gray-300 rounded-lg focus:ring-indigo-500 focus:border-indigo-500"
          placeholder="Contoh: Komsel Pemuda A"
          disabled={isPending}
        />
      </div>

      {/* Pemimpin Komsel (PK) */}
      <div>
        <label htmlFor="leaderId" className="block text-sm font-medium text-gray-700 mb-1">
          Pemimpin Komsel (PK)
        </label>
        <select
          id="leaderId"
          name="leaderId"
          value={selectedLeader}
          onChange={(e) => setSelectedLeader(e.target.value)}
          className="w-full p-3 border border-gray-300 rounded-lg focus:ring-indigo-500 focus:border-indigo-500 bg-white"
          disabled={isPending}
        >
          <option value="">-- Pilih Pemimpin --</option>
          {leaderOptions.map((leader) => (
            <option key={leader.id} value={leader.id}>
              {leader.fullName}
            </option>
          ))}
        </select>
        {/* Helper text untuk Admin */}
        <p className="mt-1 text-xs text-gray-500">Pemimpin yang dipilih akan otomatis diset sebagai User dengan peran 'PK' dan memiliki cellGroupId ini.</p>
      </div>

      <div className="flex justify-end space-x-3">
        {group && (
            <button 
                type="button" 
                onClick={() => {
                    if (confirm('Apakah Anda yakin ingin menghapus Kelompok Sel ini?')) {
                        const deleteFormData = new FormData();
                        deleteFormData.append('id', group.id);
                        // Membuat Action untuk Delete
                        const deleteAction = async (formData: FormData) => {
                            const id = formData.get('id') as string;
                            if (!id) return { error: 'ID tidak ditemukan untuk penghapusan.' };
                            // Karena Server Action butuh path, kita buat simulasi, namun di dunia nyata, 
                            // fungsi `action` ini akan berisi logic delete juga.
                            // Untuk saat ini, kita akan mock aksi delete di sini.
                            const deleteResult = await action(deleteFormData);
                            setMessage(deleteResult);
                            // Real life: window.location.reload() atau redirect ke halaman utama groups.
                        };
                        handleSubmit(deleteFormData); 
                    }
                }} 
                disabled={isPending} 
                className="px-4 py-2 text-sm font-medium text-white bg-red-500 rounded-lg shadow-md hover:bg-red-600 transition duration-150 disabled:bg-red-300"
            >
                {isPending ? 'Menghapus...' : 'Hapus'}
            </button>
        )}
        <button
          type="submit"
          disabled={isPending}
          className="px-6 py-3 text-sm font-medium text-white bg-indigo-600 rounded-lg shadow-md hover:bg-indigo-700 transition duration-150 disabled:bg-indigo-400"
        >
          {isPending ? 'Memproses...' : (group ? 'Simpan Perubahan' : 'Tambah Kelompok Sel')}
        </button>
      </div>
    </form>
  );
}
